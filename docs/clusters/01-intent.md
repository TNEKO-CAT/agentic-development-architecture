# C1 — Intent Engineering (v0.3)

## 公開契約

- Input: Problem / Desire, Business Context
- Output: Requirements Specification
- External Inputs: 現状業務、利用者、予算・法的・技術的制約、成功条件の意思決定
- 完了条件（概念）：すべてのCapabilityに目的があり、要求範囲・優先順位・成功条件が明確である。

GORE、Requirements Engineering、Impact Mapping、Quality Attribute Analysisの活動を集約する。

## 統合要素（原案）

| 元の概念 | 統合後 | 表現対象 |
|---|---|---|
| GORE Goal、Impact Mapping Why、User Story Value | Objective | 実現したい状態・価値・目的 |
| GORE下位目標、機能要求、Feature | Capability | アプリケーションの提供能力 |
| Actor、Stakeholder、Impact Mapping Who | Stakeholder | 利害関係のある主体 |
| 非機能要求、品質属性、品質シナリオ | Quality Requirement | 品質と達成条件 |
| 前提条件、スコープ、技術制約 | Scope / Constraint | 開発範囲・許容条件 |
| Goal Satisfaction、Success Criteria、KPI | Success Criterion | 目的の達成判断基準 |
| Obstacle Analysis、要求分析の不確定事項 | Risk / External Input Request | 阻害要因・必要な外部情報 |

## 内部プロセス（5）

| Process | Input | Output |
|---|---|---|
| Intent Resolution | 課題・欲求・背景 | Objective、Stakeholder |
| Value Definition | Objective・現状の課題 | Success Criterion |
| Capability Derivation | Objective・Stakeholder | Capability |
| Constraint Resolution | Capability・利用環境 | Scope、Constraint |
| Quality Definition | Objective・利用環境・制約 | Quality Requirement |

## 境界とレビュー

C2へ渡すRequirementsには目的、成功条件、機能・品質要求、スコープ、制約、ステークホルダーが含まれる。C1の単独承認は通常不要。Gate 1でC2の成果物と合わせて目的・要求・範囲の妥当性を確認する。

### C2との主体の区別

C1が渡すのは、目的や成果の影響を受けるStakeholderの情報。仕様上の役割としてActorを置くか、その役割をどう区別するかは[C2](02-behavior.md#actorの配置)で扱う（D-28）。
