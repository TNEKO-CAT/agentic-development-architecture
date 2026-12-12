# C5 — Assurance Engineering (v0.3)

## 公開契約

- Input: Application Candidate, Verification Evidence, Approved Specifications, Operational Context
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

## 内部プロセス（6）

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
