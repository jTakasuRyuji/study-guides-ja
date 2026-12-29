# Azure AZ-802 学習ガイド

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
