# Azure AZ-401 学習ガイド


## 試験メトリクス

| 項目 | 内容 |
|---|---|
| 出題数 | 全40〜60問程度（採点問題＋非採点問題。内訳・非採点問題数は公式未公表。Microsoft公式は「ほとんどの認定試験は通常40〜60問で、試験により変動する」とし、「一部の問題はスコアに含まれない場合がある」とするが、その数は示していない） |
| 試験時間 | 公式未公表（個別試験時間。確認時点ではbeta試験。Microsoft公式共通表ではExpert試験はラボなし100分（着席120分）、ラボを含む可能性がある場合は120分（着席140分）で、ラボ有無の試験一覧は非公表・試験時間は申込時に表示される） |
| 合格ライン | 700 / 1,000点（1〜1,000のスケールドスコアで700以上が合格。70%正解と同義ではない） |
| 安全ボーダー | 820点以上（推定。算出式：安全ボーダー＝合格ライン＋120点＝700点＋120点＝820点／1,000点満点。『テストファースト学習法』の理論による目安で、公式基準ではなく、スケールドスコアのため正答率への単純換算はできない） |
| 1問の重み | 算出不可（採点問題数が公式未公表のため。平準換算（満点÷採点問題数）による目安で、実際の配点は非公開・問題ごとに異なる場合がある） |
| 資格更新条件 | 有効期間1年（Associate／Expert／Specialty認定は年次失効）。失効前6か月の更新可能期間にMicrosoft Learnの無料オンライン更新アセスメントに合格すると、失効日から1年延長される。更新アセスメントは短時間・非監督・オープンブックで、失効前まで複数回受験できる |
| リテイクポリシー | 初回不合格後は24時間待機。以降の再受験は各回14日待機。同一試験は初回受験日から12か月以内に最大5回まで（5回不合格の場合は初回受験日から12か月後に再受験可）。合格済み試験は認定が失効するまで再受験不可。再受験料は都度支払い（該当する場合）。ただしbeta試験はbeta期間中に1回のみ受験可で、betaで不合格の場合は正式版（live）開始後に再受験でき、以降は共通ポリシーが適用される |

出典：https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-401、https://learn.microsoft.com/en-us/credentials/support/exam-duration-exam-experience、https://learn.microsoft.com/en-us/credentials/certifications/exam-scoring-reports、https://learn.microsoft.com/en-us/credentials/certifications/renew-your-microsoft-certification、https://learn.microsoft.com/en-us/credentials/support/retake-policy（確認日：2026-12-29）

このスタディガイドは、**Microsoft Certified: Agentic DevOps Engineer Expert**（Designing and Implementing Microsoft Agentic DevOps Solutions）試験に向けた日本語シラバスまとめ＆学習ガイドです。
模擬問題は演習ハブ『きっぷうりば』に一本化する運用のため、このガイドには問題・模擬試験を含みません。
👉 **[演習ハブ『きっぷうりば』](https://jtakasuryuji.github.io/test-first-study-hub/)**（対応ページが無い資格はハブトップからどうぞ）

## はじめに (Introduction)
- **公式シラバス／試験ガイド**: https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-401
- **準拠版**: 公式スタディガイド掲載のSkills measured（2026年12月29日確認。2026年10月にbeta開始、2026年12月に一般提供予定と発表。資格取得にはGH-300またはAZ-104も必要と発表されている）
- **確認日**: 2026年12月29日
- **合格スコア**: 700 / 1,000（Microsoft認定試験）
- **対象者**: AI支援ツール（GitHub Copilot等）を統合して継続的デリバリーを実現するDevOpsエンジニア向け。YAML、KQL、Bicepの実務経験と、Azure DevOps／GitHub双方の実装経験が前提。旧AZ-400（2027年2月1日廃止予定）の後継。

## 目次
1. 分野 1: プロセスとコミュニケーションの設計と実装 (15–20%)
2. 分野 2: ソースコントロール戦略の設計と実装 (10–15%)
3. 分野 3: ビルドとリリースパイプラインの設計と実装 (35–40%)
4. 分野 4: セキュリティとコンプライアンス計画の設計と実装 (15–20%)
5. 分野 5: インストゥルメンテーション戦略の実装 (15–20%)

## 分野 1: プロセスとコミュニケーションの設計と実装 (15–20%)
- トレーサビリティと作業フロー：計画・ビルド・デプロイ・運用の構造、フィードバックサイクル、Azure Boardsによる追跡、リポジトリ／バグ／品質のトレーサビリティ
- DevOpsの成功指標：ビジネスKPIの指標化、AI支援ツールによるクエリ実装
- コラボレーションとコミュニケーション：AI支援によるドキュメント作成、エージェント開発の要件と制約（agents／skills／loops）、MCPサーバー構成（Azure DevOps／GitHub）、Webhook／MCP／skillsによる統合、Azure BoardsとGitHubの連携

## 分野 2: ソースコントロール戦略の設計と実装 (10–15%)
- ブランチ戦略：トランクベース、機能ブランチ、リリースブランチ、Git Worktree、Git flow、GitHub flow、PRワークフローとブランチポリシー／保護ルール、Copilot向け設定
- リポジトリ管理：アクセス許可、タグ、トレーサビリティ（コード品質／カバレッジ／ディープリンク）、Gitフック、Azure DevOpsからGitHubへの移行、Gitコマンドによるデータ復旧・削除

## 分野 3: ビルドとリリースパイプラインの設計と実装 (35–40%)
- パッケージ管理：Azure Artifacts／GitHub Packages、フィードとビュー、依存関係バージョニング（SemVer／CalVer）、パイプライン成果物のバージョニング
- テスト戦略：品質・リリースゲート、CopilotとMCPによるゲート実装、単体／統合／負荷テスト、パイプライン内テストと結果文書化、コードカバレッジ分析
- Azure DevOps Pipelines／GitHub Actions：ソリューション選定、エージェント／ランナー基盤、Azure PipelinesとGitHubリポジトリの統合、CopilotによるYAML開発、トリガー規則、並列・マルチステージパイプライン、再利用要素（YAMLテンプレート等）、環境チェックと承認、GitHub Agentic Workflows
- デプロイメント：ブルーグリーン、カナリア、リング、段階的公開、フィーチャーフラグ、A/Bテスト、依存関係の順序、ダウンタイム最小化（スロットスワップ等）、ホットフィックス、回復性、コンテナー／バイナリ／スクリプト／DBタスク
- IaC：IaCと構成管理の戦略、アプリインフラの構成管理
- パイプライン保守：健全性監視（失敗率／所要時間／不安定テスト）、コスト・時間・性能・信頼性の最適化、成果物保持戦略

## 分野 4: セキュリティとコンプライアンス計画の設計と実装 (15–20%)
- 認証と認可：EntraサービスプリンシパルとマネージドIDの使い分け、GitHub認証（GitHub Apps／GITHUB_TOKEN／PAT）、シークレットレス認証、サービス接続とPAT、アクセス許可とアクセスレベル、プロジェクト構成
- 機密情報管理：Key Vault統合、シークレット／キー／証明書、セキュアファイルとGitHub Secrets、漏えい防止設計
- セキュリティとコンプライアンススキャンの自動化：スキャン戦略、GitHub Advanced Security（依存関係／コード／シークレットスキャン）、Defender for Cloud DevOps Security連携

## 分野 5: インストゥルメンテーション戦略の実装 (15–20%)
- プラットフォーム監視：ダッシュボード（フロー／サイクルタイム／復旧時間／リードタイム）、Azure Monitor／Log Analytics統合、GitHub Insights、アラート構成
- AIエージェントによるワークロード監視：Azure Copilot Observability Agent、Azure SRE Agentの展開・構成・調査
- AIエージェントによる指標分析：インフラ性能指標、アプリテレメトリ、Application Insightsによる分散トレーシング、Copilotエージェントログ、KQLによる自然言語クエリ

## 免責

本ガイドは公式シラバス／試験ガイドに基づく独自のまとめであり、公式情報ではありません。
試験範囲・出題形式・サービス仕様は変更されることがあります。受験の際は必ず公式情報を確認してください。
内容の正確性について保証するものではなく、本資料の利用により生じた損害について責任を負いません。

出典: https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-401（2026年12月29日確認）
