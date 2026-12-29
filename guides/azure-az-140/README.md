# Azure AZ-140 学習ガイド

このスタディガイドは、**Microsoft Certified: Azure Virtual Desktop Specialty**（Configuring and Operating Microsoft Azure Virtual Desktop）試験に向けた日本語シラバスまとめ＆学習ガイドです。
模擬問題は演習ハブ『きっぷうりば』に一本化する運用のため、このガイドには問題・模擬試験を含みません。
👉 **[演習ハブ『きっぷうりば』](https://jtakasuryuji.github.io/test-first-study-hub/)**（対応ページが無い資格はハブトップからどうぞ）

## はじめに (Introduction)
- **公式シラバス／試験ガイド**: https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-140
- **準拠版**: Skills measured as of July 20, 2026
- **確認日**: 2026年12月29日
- **合格スコア**: 700 / 1,000（Microsoft認定試験）
- **対象者**: Azure Virtual Desktop（AVD）の設計・実装・管理・保守の専門知識を持つサーバー／デスクトップ管理者向け。コンピューティング、ネットワーク、ID、ストレージ、回復性の経験が前提。

## 目次
1. 分野 1: Azure Virtual Desktopインフラストラクチャの計画と実装 (40–45%)
2. 分野 2: IDとセキュリティの計画と実装 (15–20%)
3. 分野 3: ユーザー環境とアプリの計画と実装 (20–25%)
4. 分野 4: Azure Virtual Desktopインフラストラクチャの監視と保守 (10–15%)

## 分野 1: Azure Virtual Desktopインフラストラクチャの計画と実装 (40–45%)
- ネットワーク：容量・速度要件、セッションホストのネットワーク構成、RDP Shortpath／Multipath／QoS、Private Link、接続監視とトラブルシューティング
- ユーザーデータ用ストレージ：FSLogixコンポーネント、ストレージアカウント、ファイル共有、Azure NetApp Files
- ホストプールとセッションホストの計画：管理階層、OS選定、ライセンスモデル、アーキテクチャ、パフォーマンス／容量設計
- ホストプールとセッションホストの実装：ポータル作成、PowerShell／CLI／ARM／Bicepによる自動化、設定、ライセンス（Windowsクライアントアクセス／RDS CAL）
- セッションホストイメージ：手動作成、Azure VM Image Builder、ライフサイクル管理、更新適用、Azure Compute Gallery

## 分野 2: IDとセキュリティの計画と実装 (15–20%)
- ID統合：AD DS／Microsoft Entra ID／Microsoft Entra Domain Servicesのシナリオ選定、Azure RBAC、条件付きアクセス、パスワードレス／スマートカード／MFA、Entraシングルサインオン
- セキュリティ：Defender for Cloud、Defender Antivirus／Defender for Endpoint、UDR／NSG／Azure Firewall、Bastion／JITアクセス、App Control for Business、Controlled Folder Access、Confidential VM／Trusted Launch

## 分野 3: ユーザー環境とアプリの計画と実装 (20–25%)
- FSLogix：構成推奨、Profile Container、ODFC Container、Cloud Cache、Application Masking
- ユーザーエクスペリエンスとクライアント設定：クライアント選定・展開、デバイス／マルチメディアリダイレクト、印刷とUniversal Print、Intune／グループポリシー、RDPプロパティ、セッションタイムアウト、Start VM on Connect、個人用デスクトップ割当
- アプリのインストールと構成：展開方法、アプリケーショングループ、RemoteApp公開、Microsoft 365 Apps、OneDrive、Teams（WebRTC Redirector）、ブラウザー、App attach

## 分野 4: Azure Virtual Desktopインフラストラクチャの監視と保守 (10–15%)
- 監視と管理：ログ収集・分析、Azure Monitor、AVD Insightsワークブック、容量・パフォーマンス最適化、オートスケール、セッション／アプリケーショングループ管理
- 更新・バックアップ・災害復旧：更新戦略、DR計画、マルチリージョン、バックアップ戦略、FSLogixプロファイル／個人用デスクトップ／イメージの保護

## 免責

本ガイドは公式シラバス／試験ガイドに基づく独自のまとめであり、公式情報ではありません。
試験範囲・出題形式・サービス仕様は変更されることがあります。受験の際は必ず公式情報を確認してください。
内容の正確性について保証するものではなく、本資料の利用により生じた損害について責任を負いません。

出典: https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-140（2026年12月29日確認）
