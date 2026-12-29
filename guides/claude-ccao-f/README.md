# Claude CCAO-F 学習ガイド


## 試験メトリクス

| 項目 | 内容 |
|---|---|
| 出題数 | 全70問（採点60問＋非採点10問） |
| 試験時間 | 120分（チェックイン等を含む着席時間は約135分） |
| 合格ライン | 720点以上（100〜1,000点のスケールドスコア、満点1,000点） |
| 安全ボーダー | 840点以上（推定。算出式：安全ボーダー＝合格ライン＋120点＝720点＋120点＝840点／1,000点満点。『テストファースト学習法』の理論による目安で、公式基準ではなく、スケールドスコアのため正答率への単純換算はできない） |
| 1問の重み | 約16.7点/問（1,000点満点÷採点60問。平準換算（満点÷採点問題数）による目安で、実際の配点は非公開・問題ごとに異なる場合がある） |
| 資格更新条件 | 有効期間は取得日から12か月。期限内の更新はAnthropic Partner Academyでの無料・非監視（non-proctored）の評価（直近の変更点の確認）に合格することで更新。失効した場合は通常試験を全額負担で再受験 |
| リテイクポリシー | 不合格後は1回目14日、2回目30日、3回目90日の待機期間が必要。同一試験は直近12か月間に最大4回まで |

出典：https://anthropic-partners.skilljar.com/page/faq-certifications（確認日：2026-12-29）

このスタディガイドは、**Claude Certified Associate – Foundations（CCAO-F）**（Anthropic）試験に向けた日本語シラバスまとめ＆学習ガイドです。
模擬問題は演習ハブ『きっぷうりば』に一本化する運用のため、このガイドには問題・模擬試験を含みません。
👉 **[演習ハブ『きっぷうりば』](https://jtakasuryuji.github.io/test-first-study-hub/)**（対応ページが無い資格はハブトップからどうぞ）

## はじめに (Introduction)
- **公式シラバス／試験ガイド**: https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946609/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf
- **準拠版**: Exam Guide Version 1.1（2026年12月7日適用）。2026年12月6日までの旧版（60問・7分野）とは問題数・分野構成が異なるため、旧教材の配分は使わないこと
- **確認日**: 2026年12月29日
- **試験形式**: 70問（採点対象60問＋採点されない10問。どれが採点外かは示されない）・120分、シナリオ型多肢選択（選ぶ数は問題ごとに提示）。合格は100〜1,000点スケールで720点。受験料99米ドル、有効期間12か月。監督付きオンラインまたはテストセンターで実施
- **対象者**: Claudeを業務の中核ツールとして使う実務者（オペレーション、マーケティング、プロジェクトマネジメント、教育、コミュニケーション、HR、一般知識労働など）。前提資格・必須コースはなく、業務での日常的なClaude利用経験が推奨される。API開発やエージェントシステム設計は対象外で、それらはClaude Architect／Developer資格の範囲
- **受験資格の注意**: Claude認定試験はClaude Partner Network加盟組織に所属する人が対象で、登録はAnthropic Partner Academy経由。申込前に公式の受験資格を必ず確認すること
- **言語**: 英語・日本語（公式FAQで確認。予約時に選択）
- **出題の性格**: 業務シナリオでの判断を問う。料金・コンテキストウィンドウサイズ・レート制限などの公表数値の暗記は求められない（公式ガイド明記）

全分野に通底する考え方として、AnthropicのAI Fluencyフレームワークの4つの能力（4Ds）がある。
- **Delegation（委任）**: 何をAIに任せ、何を人が保持するか
- **Description（記述）**: 目的・文脈・形式・制約を明確に伝える
- **Discernment（識別）**: 出力が使える品質かを見極める
- **Diligence（勤勉・責任）**: 事実確認を含め、AI利用の結果に責任を持ち、透明性を保つ

## 目次
1. 分野 1: Task Definition and Prompting（タスク定義とプロンプティング） (15%)
2. 分野 2: Output Evaluation and Quality Control（出力評価と品質管理） (20%)
3. 分野 3: Capability, Model, and Context Selection（機能・モデル・コンテキストの選択） (15%)
4. 分野 4: Workflow Design and Integration（ワークフロー設計と統合） (18%)
5. 分野 5: Configuration and Knowledge Management（設定と知識管理） (15%)
6. 分野 6: Responsible Use, Data Protection, and Governance（責任ある利用・データ保護・ガバナンス） (17%)

## 分野 1: Task Definition and Prompting（タスク定義とプロンプティング） (15%)
- Prompt Construction（プロンプト構築）：業務目的・読み手・制約・素材に沿って、役割・文脈・タスク・出力形式、そしてClaudeが既定では知らない文脈を与え、目的に合う初回応答を引き出す
- Task Decomposition and Sequencing（タスク分解と順序付け）：1回の依頼では大きすぎる成果物を段階プロンプト・フォローアップ・Projectワークフローに分解し、ステップ間に検証チェックポイントを置く。タスク種別によるプロンプティング戦略の違いも含む
- Prompt Diagnosis and Iteration（プロンプト診断と反復）：不調なプロンプトと出力を分析し、文脈不足・指示の曖昧さ・制約欠如・戦略の不適合といった仕様の欠落に原因を帰属させる。反復するか、作り直すか、方針を変えるかの判断

## 分野 2: Output Evaluation and Quality Control（出力評価と品質管理） (20%)
- Output Evaluation and Fitness for Purpose（出力評価と目的適合性）：要件・素材・専門基準に照らして正確さ・完全さ・関連性・目的適合性を評価し、「そのまま使える／要修正／人の手直しが必要」に分類する
- Hallucination Detection and Verification（ハルシネーション検出と検証）：捏造された引用、自信ありげな作り話の詳細、矛盾、バイアスといった裏付けのない内容を見抜き、出典確認・引用照合・独立した裏取りを使用前に行う
- Review Depth and Escalation（レビューの深さとエスカレーション）：誤りの影響度と説明責任に応じて検証の深さを決める。内部ドラフトと外部提出物の基準の違い、独立検証・修正・人のレビューへのエスカレーション判断
- Output Adaptation and Format Selection（出力の適応と形式選択）：読み手・配信経路に合わせて編集・適応し、インライン回答、Artifacts、構造化データ、正確さが必須な計算のコード実行結果、Skill生成ドキュメントなど形式を選ぶ

## 分野 3: Capability, Model, and Context Selection（機能・モデル・コンテキストの選択） (15%)
- Capability Selection（機能選択）：チャット、Projects、Artifacts、リサーチ、コード実行分析、Skills、コネクタ、メモリの中から、タスクに最適な組み合わせを選ぶ
- Model and Effort Selection（モデルとエフォートの選択）：モデル階層とエフォートレベルを品質・速度・コストの要件に照らして評価する。速く安い選択肢が正しい場面の見極めと、代替案に対する選択理由の説明
- Context and Memory Management（コンテキストとメモリの管理）：長期・複数セッションの作業で、再開・要約・Projectへの永続化・メモリ活用の使い分け。メモリの見直し・編集・削除とインコグニートチャットによる品質維持

## 分野 4: Workflow Design and Integration（ワークフロー設計と統合） (18%)
- End-to-End Deliverable Workflows（成果物のエンドツーエンド・ワークフロー）：要件分析、出典付きリサーチ、コード実行によるデータ分析、実行可能な計画への統合まで、成果物のライフサイクル全体にClaudeを適用する
- Delegation and Workflow Redesign（委任とワークフロー再設計）：タスクの可逆性、影響度、人の判断・共感の必要性、説明責任といったDelegationの基準で各ステップを「AI実行／人が保持／人がレビュー」に割り振る。過剰委任の認識も含む
- Repeatable Workflow Design（再利用可能なワークフロー設計）：手作業や場当たり的プロンプトの繰り返しタスクを、Projects・Skills・コネクタ・コード実行ステップで再現可能に設計し、利用者や実行回が変わっても一貫させる。同僚へ引き継げる形にする
- Capability Communication（能力の伝え方）：AIに不慣れなステークホルダーに、Claudeにできること・できないこと、人が保持する監督、現実的な期待値を、誇張も過小評価もなく伝える

## 分野 5: Configuration and Knowledge Management（設定と知識管理） (15%)
- Project Configuration（Project設定）：繰り返しユースケースに合わせて指示・知識ソース・Skills・スコープ付きメモリを設定し、要件ごとに「指示／知識ソース／Skill」のどれで持つか選ぶ。無関係な作業の流れは分離する
- Connector and Knowledge Management（コネクタと知識管理）：Google DriveやGmailなどの接続、アップロードとコネクタのトレードオフ、アップロード資料のキュレーション、接続知識の鮮度・関連性維持とノイズ除去
- Persistent-Instruction Design（永続指示の設計）：Project指示などの永続指示と都度プロンプトの役割分担を設計し、出力の一貫性を保つ
- Configuration Lifecycle and Degradation（設定のライフサイクルと劣化）：出力品質が変わった既存設定について、指示・知識の鮮度・Skillのバージョン・蓄積メモリのどの層が原因か切り分け、性能を回復する

## 分野 6: Responsible Use, Data Protection, and Governance（責任ある利用・データ保護・ガバナンス） (17%)
- Use-Case Appropriateness（ユースケースの適切性）：タスク適合性、委任の限界、第三者Skills・コネクタへの信頼、Anthropic Usage Policyに照らして「適切／安全策付きで適切／不適切」に分類し、根拠を文書化する
- Data Protection in Practice（実務でのデータ保護）：機密・規制対象情報を扱う際の分類、墨消し・匿名化、コード実行分析へのアップロード判断、メモリとインコグニートの制御を、組織ポリシーに沿って行う
- Policy, Ethics, and Diligence（ポリシー・倫理・Diligence）：実際の利用パターンを組織のAIポリシーに照らして分析し、コンプライアンスの欠落、倫理リスク、Diligenceの欠落を見分ける。ポリシーの欠落と教育の欠落の区別と是正策

## 学習の進め方（公式ガイドの推奨に基づく）
- 公式ガイドのブループリント（第5節）で自己評価し、弱い分野から潰す
- AI Fluencyフレームワークの4Dsを全分野の土台として押さえる
- claude.aiの公式ドキュメント／ヘルプ（プロンプティング、Projects、Artifacts、Skills、リサーチ、コード実行分析、コネクタ、メモリとインコグニート、Usage Policy）を確認する
- 実務でClaudeを使う：繰り返しタスク用に指示・知識ソース・Skill付きのProjectを最低1つ構成し、業務データソースを接続し、メモリの見直し・編集・削除を試す
- 公式ガイドのサンプル問題で出題形式に慣れる
- 配点の大きい分野2（20%）・分野4（18%）・分野6（17%）を厚めに、ただし分野間の差は小さいため全分野をまんべんなく

## 免責

本ガイドは公式シラバス／試験ガイドに基づく独自のまとめであり、公式情報ではありません。
試験範囲・出題形式・サービス仕様は変更されることがあります。受験の際は必ず公式情報を確認してください。
内容の正確性について保証するものではなく、本資料の利用により生じた損害について責任を負いません。

出典: https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946609/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf（2026年12月29日確認）
