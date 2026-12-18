# C4 — Implementation Engineering (v0.3)

## 公開契約

- Input: Gate 1で承認済みの仕様の対応版、Gate 2で承認済みのSoftware Design Specification、Implementation Context
- Output: Application Candidate, Verification Evidence
- External Inputs: 実行環境、外部サービス接続条件、権限、正式なテストデータ

Planning、TDD、ATDD、BDD Automation、PBT、Contract Testing、Mutation Testing、Architecture Fitness Functions、Refactoringを集約する。

## 統合要素（原案）

| 元の概念 | 統合後 | 表現対象 |
|---|---|---|
| ATDD Acceptance Test、BDD Automation | Behavior Verification | 外部挙動の検証 |
| TDD Unit Test | Implementation Verification | 実装単位の正しさ |
| DbC事前・事後条件、Contract Testing | Contract Verification | 契約適合性 |
| PBT Property、DDD Invariantの検証 | Invariant Verification | 維持すべき性質 |
| Architecture Testing、Fitness Functions | Structural Verification | 構造制約への適合性 |
| Mutation Testing | Verification Effectiveness | 検証の検出能力 |
| Task Decomposition、実装計画 | Work Unit | Agentが実行・完了管理する作業単位 |
| Refactoring、内部構造改善 | Internal Optimization | 公開契約を維持した内部改善 |

## Verification Obligation（原案）

承認済み仕様・設計から「何を示さなければならないか」を導出する。Behavior Example、Rule、Invariant、Public Contract、Dependency Constraint、Quality Requirementに対応する義務。Verification DesignでTests / Checksを作成する。Agentが検証方法を選択できるが、承認済み仕様由来の義務を削除・緩和してはならない。


## 内部プロセス（v0.3原案、6工程）

候補生成と版付き証跡の受け渡しは、[レビュー後の確定方針](#c4レビュー後の確定方針)を優先する。

| Process | Input | Output |
|---|---|---|
| Obligation Derivation | Specification・Design | Verification Obligation |
| Work Planning | Obligation・Structural Unit | Work Unit |
| Verification Design | Obligation・既存コード | Tests / Checks |
| Implementation | Work Unit・Tests | Source Code |
| Verification Execution | Source Code・Tests | Verification Evidence |
| Internal Optimization | Code・Evidence・設計制約 | 改善された実装 |

Red → Green → RefactorをAgentが反復し、変更後に再検証する。

## レビュー境界

通常時の人間による必須レビューはない。仕様・公開契約・モジュール境界に変更が必要になれば上位工程へChange Requestを返す。承認済み期待値をテスト通過のために書き換えない。

## C3からの引き渡し

[C3の確定方針](03-structural.md#c3レビュー後の確定方針)（D-22・D-23）に従い、Gate 2で承認されたSoftware Design Specificationの責務・担当境界・公開契約・適合を確認する観点の対応を、作業分解と適合検証の根拠にする。承認済み境界内の実装詳細はAgentに委譲し、越境責務の未割当・移管や公開契約の変更が必要ならC3へ差し戻す。上位の業務仕様・受け入れ条件を変更する場合は該当する上流工程に戻す。通常の人間レビューは追加しない。検証の方式と証跡の詳細は[別途具体化する](../design-details/review-details.md#c4の検証設計)。

## C4レビュー後の確定方針

[D-24・D-25](../governance/decisions.md)で確定。上のv0.3原案に対する責務・成果物契約の差分であり、内部工程の順序やリリース条件は規定しない。

- **判定根拠と検証の分担**：C2が期待挙動・受け入れ条件を、C3が公開契約・配置や依存の設計条件を渡す。C4は承認済みの仕様・設計を根拠に、検証手法と自動判定できる実行物を作る。現実の実装結果から期待値を逆算せず、上流の基準を変える必要があれば差し戻す。通常の必須人間レビューは追加しない。
- **候補と証跡の生成**：C4は承認済み仕様・設計の範囲で既存のビルド定義を使うか、必要に応じてビルド定義を用意し、最終ソースとその定義からApplication Candidateを生成する。候補とともにC5へ渡すVerification Evidenceから、検証対象と版、関連実行条件、判定根拠、使用した検証資産をたどれるようにする。C4の候補生成は提供承認ではない。
- **証跡の再利用**：同じ検証資産・関連実行条件のもと、検証対象と判定根拠が変わっていないと確認できる証跡に限り再利用する。確認できない証跡で新版を検証済みとしない。

[検証工程の詳細・検討案](../design-details/review-details.md#c4の検証設計) ／ [保留中のリリース運用](../design-details/review-details.md#リリースと全件再検証)
