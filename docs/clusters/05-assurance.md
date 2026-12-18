# C5 — Assurance Engineering (v0.3)

この文書はv0.3原案と[レビュー後の確定方針](#c5レビュー後の確定方針)を分けて記録する。現在の設計作業では確定方針を優先する。

## 公開契約

- Input: C4のApplication CandidateとVerification Evidence、Gate 1で承認済みの仕様の対応版、Gate 2で承認済みのSoftware Design Specification、Operational Context
- Output: Release Candidate, Assurance Report
- After Approval: Application
- External Inputs: 実際の利用環境、ユーザー評価、本番条件、リリース権限

V&V、Acceptance Testing、Quality Testing、Deliveryを集約。実装の完成と、利用価値・提供可能性の確認は異なる。利用後にしか測れない目標は未検証事項として保持し、Agentの推測で達成扱いにしない。

## 統合要素（原案）

| 元の概念 | 統合後 | 表現対象 |
|---|---|---|
| System / Integration / E2E Testing | System Conformance | アプリケーション全体の仕様適合性 |
| 性能・セキュリティ・信頼性試験 | Quality Conformance | 品質要求への適合性 |
| Validation、User Acceptance Testing | Value Validation | 目的や期待を満たすこと |
| Build、Packaging、Deployment Preparation | Release Preparation | 配布成果物の準備 |
| Operational Readiness、復旧、Rollback | Operational Readiness | 安全に運用・復旧できる状態 |
| 検証結果、品質報告、既知の問題 | Assurance Evidence | 提供判断に必要な情報 |

## 内部プロセス（v0.3原案、6工程）

証跡の適用評価、配布・運用固有の確認、Assurance Reportの生成は、[レビュー後の確定方針](#c5レビュー後の確定方針)を優先する。

| Process | Input | Output |
|---|---|---|
| System Assessment | Candidate・Specification・Design | System Conformance Evidence |
| Quality Assessment | Candidate・Quality Requirement | Quality Evidence |
| Value Assessment | Candidate・Objective・利用結果 | Validation Evidence |
| Release Preparation | Candidate・配布条件 | Release Candidate |
| Readiness Assessment | Release Candidate・運用環境 | Operational Evidence |
| Delivery | 承認済みRelease Candidate・提供権限 | Application |


## Gate 3 — Acceptance / Release

アプリケーション全体の機能・品質・利用価値、統合動作、既知の問題、未検証事項、配布・運用・復旧の準備を確認する。提供権限を得てDeliveryを実施する。形式的な合格やテスト成功だけでは未知の不具合や価値達成まで保証しない。

## C5レビュー後の確定方針

[D-26・D-27](../governance/decisions.md)で確定。C4の候補・検証証跡の生成責任は[D-24・D-25](04-implementation.md#c4レビュー後の確定方針)から変更しない。

- **C4からの入力**：Application Candidateと、検証した対象・版・条件を特定できるVerification Evidence。C5は承認済み仕様・設計と配布・運用の前提も参照する。
- **C5の責務**：C4のApplication CandidateをもとにRelease Candidateを準備し、Release Candidateから元のApplication Candidateの版をたどれるようにする。C4の証跡が実際のRelease Candidateに適用できる範囲と不足を判断し、配布・運用で新たに必要になる確認を担う。C4の適合性検証を別基準でやり直したり、適用できない証跡で提供候補を検証済みにしたりしない。要求・仕様、設計、実装・検証資産の不足は該当する生成元へ差し戻し、配布・運用準備の不足はC5で扱う（D-16）。
- **Gate 3への出力**：C5がRelease Candidateと、その版に対応するAssurance Reportを作成する。Reportは機械検証の証跡、外部Evaluation、既知の制限と未確認事項を区別する。外部評価が必要ならControl Planeを通じて依頼し、結果がなければ未評価とする。提供可否は人がGate 3で決め、C5の評価や外部の回答はその承認を代替しない。
- **保留**：全件チェックの時期、公開の具体条件、停止・ロールバックなどは[リリース設計](../design-details/review-details.md#リリースと全件再検証)で扱う。この方針は全件チェックを不要とするものではない。
