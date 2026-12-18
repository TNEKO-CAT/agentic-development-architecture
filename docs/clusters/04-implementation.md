# C4 — Implementation Engineering (v0.3)

## 公開契約

- Input: Application Specification, Software Design Specification, Implementation Context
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


## 内部プロセス（6）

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

[C3の確定方針](03-structural.md#c3レビュー後の確定方針)（D-22・D-23）に従い、Gate 2で承認されたSoftware Design Specificationの責務・担当境界・公開契約・適合を確認する観点の対応を、作業分解と適合検証の根拠にする。承認済み境界内の実装詳細はAgentに委譲し、越境責務の未割当・移管や公開契約の変更が必要ならC3へ差し戻す。上位の業務仕様・受け入れ条件を変更する場合は該当する上流工程に戻す。通常の人間レビューは追加しない。Verificationの方式・Evidenceの詳細は次のレビュー事項とする。
