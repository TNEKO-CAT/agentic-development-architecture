# v0.3 — 統合要素の意味・粒度の確認

現行の各クラスタ文書の統合表を補完するレビュー記録。原案の名称や意味を変更しない。元の概念・統合後名称・表現対象は各クラスタ文書にあり、ここでは対応する評価と理由を記録する。

判定：同等＝意味・粒度がほぼ同じ、一般化＝より抽象的な概念、集約＝異なる概念を一つの情報構造にまとめる、要注意＝差異が失われる恐れ。

| Cluster | 統合後 | 判定 | 理由・維持すべき区別 |
|---|---|---|---|
| C1 | Objective | 一般化 | 目的、価値、達成状態 |
| C1 | Capability | 要注意 | 下位目標が必ず提供能力とは限らない。Objective/Sub-objectiveとCapabilityを区別 |
| C1 | Stakeholder | 要注意 | 利害関係者は必ずしもシステムと相互作用するActorではない |
| C1 | Quality Requirement | 集約 | 品質属性と具体的要求・測定可能なシナリオは異なる |
| C1 | Scope / Constraint | 集約 | 対象範囲、前提、制約は異なる |
| C1 | Success Criterion | 集約 | 目標の達成判断、測定指標、閾値 |
| C1 | Risk / External Input Request | 要注意 | 阻害要因と外部情報不足は別。回答してもRiskが残り得る |
| C2 | Actor | 一般化 | 業務主体とシステムに相互作用する役割 |
| C2 | Concept | 要注意 | Ubiquitous Languageは単独概念だけでなく関係・使用法・モデル整合性を含む |
| C2 | Rule | 同等 | 業務上の判断規則 |
| C2 | Invariant | 同等 | 有効な状態で維持される条件 |
| C2 | Interaction | 要注意 | Command、Query、User Action、External Event等を区別 |
| C2 | State / Transition | 集約 | 状態と変化条件 |
| C2 | Scenario | 同等 | 基本・代替・例外の利用フロー |
| C2 | Behavior Example | 同等 | 条件・操作・結果の具体例 |
| C2 | Event | 同等 | 発生済みの意味ある事実 |
| C2 | Acceptance Criterion | 要注意 | 個別の期待結果と機能全体の受け入れ条件は粒度が違う |
| C2 | Semantic Context | 一般化 | 意味やモデルが一貫して成立する範囲 |
| C2 | External Input Request | 要注意 | Questionから外部要求に変換する意図。全Questionを転送してはならない |
| C3 | Responsibility | 一般化 | 果たすべき役割・保証 |
| C3 | Knowledge Ownership | 集約 | 知識そのものと所有・管理・隠蔽関係を含む |
| C3 | Design Driver | 一般化 | 要求・品質・制約による構造選択の根拠 |
| C3 | Change Driver | 集約 | 変更理由・シナリオ・局所性の評価 |
| C3 | Structural Unit | 一般化 | 共通抽象。具体的な構造単位の意味は保存 |
| C3 | Collaboration | 一般化 | 責務間／構造単位間の協調 |
| C3 | Public Contract | 集約 | Interface（利用方法）とContract（義務・保証） |
| C3 | Dependency Constraint | 同等 | 許容／禁止される依存関係 |
| C3 | Design Decision | 集約 | 問題、代替案、選択、根拠、結果、状態を一体で記録 |
| C4 | Behavior Verification | 一般化 | 外部挙動の検証対象分類 |
| C4 | Implementation Verification | 一般化 | 実装単位の正しさの検証対象分類 |
| C4 | Contract Verification | 要注意 | 契約条件そのものと検証手法を混在させている |
| C4 | Invariant Verification | 要注意 | PropertyとInvariant、検証手法を混在させている。すべてのPropertyが不変条件とは限らない |
| C4 | Structural Verification | 一般化 | 構造制約への適合性の検証対象分類 |
| C4 | Verification Effectiveness | 一般化 | 検証手段の検出能力。検証対象そのものの品質とは区別 |
| C4 | Work Unit | 要注意 | 計画活動と作業単位を混在。PM用語を使う方針 |
| C4 | Internal Optimization | 一般化 | 公開契約を維持した内部改善 |
| C5 | System Conformance | 要注意 | テスト手法と確認したい性質の混在 |
| C5 | Quality Conformance | 一般化 | 品質要求に対する適合性 |
| C5 | Value Validation | 集約 | 目的達成の評価と受け入れ活動 |
| C5 | Release Preparation | 集約 | ビルド、配布・デプロイ準備 |
| C5 | Operational Readiness | 集約 | 運用状態と復旧・Rollback手段 |
| C5 | Assurance Evidence | 要注意 | 証跡、報告、既知の問題が混在 |

## Question → External Input Request

意図は未解決の疑問を外部通信が必要な実行イベントに変換すること。Example MappingのQuestionは既存情報で解決可能な疑問、委譲済み判断、矛盾、外部情報・意思決定を要する疑問も含み得る。Question（疑問）、Information Gap（情報不足）、Request（外部への要求）、Response（回答）は別物。Agent自身で解決できるものまで転送すると人間の確認コストが増える。外部要求への分類・変換過程が原案に不足している。

## Interface + Contract → Public Contract

同義化ではなく集約。Interfaceは操作、入出力、エラー等の利用方法。Contractは事前条件、事後条件、保証、不変条件、明示された副作用等の義務・保証。`Public`はネット公開ではなく当該境界外から利用可能という意味。シグネチャだけでは重複、永続化失敗、再送、完了保証等を把握できない。両者を一体管理するとInformation Hiding、Deep Modules、並列実装、Contract Testing、レビューが成立しやすい。契約の種類・内部不変条件の公開範囲は今後の設計事項。

## 設計判断 + ADR + 代替案 → Design Decision

同義化ではなく、問題・駆動要因・代替案・評価・選択・理由・結果・状態を一つの意思決定に紐付ける意図。ADRはアーキテクチャに関する意思決定の記録形式。Proposal、Alternative、確定Decision、Approval（権限者の行為）、Recordは別。Agentの提案を承認済み判断として扱わない。現行の区別は不十分でダッシュボード構想に伴い精緻化が必要。

## Structural Unit

Package、Module、Component、Subsystemを再帰的な共通抽象で表現する意図。Responsibility、Knowledge Ownership、Public Contract、Dependency、Children、Constraintsを共通インターフェースにできる。設計アルゴリズムの再利用、分割・統合、言語非依存の表現、承認粒度の選択が利点。

反面、粒度固有の意味や規則を失う、不必要な階層と契約を作る、実装言語への別マッピングが要る、人間の理解が難しくなる恐れ。Logical / Package / Runtime / Deployment / Security Boundaryは一致しない。包含階層と依存グラフも別。共通型で扱うことと同一視は違う。

## XXX Verification

Testより広い名称で、静的解析、型検査、依存解析、性能測定、形式検証なども含めたかった。ただし現行のBehavior/Contract/Structural等は主に検証対象分類であり、実行手法や成果物を規定しない。検証対象、合格条件、手法、実行可能物、実行、証跡、検証自体の検出力を区別すべき。ユーザーが求めるハーネス化では実行可能性と機械判定を要件にする方向。
