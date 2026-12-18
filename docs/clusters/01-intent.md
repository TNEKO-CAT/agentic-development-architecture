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
| Constraint Resolution | Objective・Success Criterion・Capability・利用環境 | Scope、Constraint、要求上のRisk（該当する場合） |
| Quality Definition | Objective・利用環境・制約 | Quality Requirement |

## 境界とレビュー

C2へ渡すRequirementsには目的、成功条件、機能・品質要求、スコープ、制約、ステークホルダーと、該当する要求上のRiskが含まれる。Requirements SpecificationはC1の独立した正本・出力であり、C2はその版を参照する。[Gate 1](../architecture/overview.md#gate-1の承認と仕様成果物)ではC2のApplication Specificationの対応版と一度に承認する。C1単独の必須ゲートは追加しない（D-32）。

### C2との主体の区別

C1が渡すのは、目的や成果の影響を受けるStakeholderの情報。仕様上の役割としてActorを置くか、その役割をどう区別するかは[C2](02-behavior.md#actorの配置)で扱う（D-28）。

### Riskの担当と受け渡し

[D-31](../governance/decisions.md)で確定。C1はObjective・Success Criterion・Scopeの達成や成立を脅かすRiskを、既存のConstraint ResolutionでRequirements Specificationに記録する。C2はRequirementsを通じて、挙動や受け入れ条件に関係するRiskを参照する。専用の成果物や承認は追加しない。

各工程が、自身の判断に影響するRiskを担当する。後工程で見つかったRiskは、その工程で扱えるならそこで扱い、承認済みの上流判断を変える必要がある場合だけ、Control Planeを通じて該当する工程に戻す。Riskは判断対象への阻害要因であり、事実の不足（Information Gap）や、その解消を外部に依頼するRequestとは区別する。
