# 現行ベースライン：v0.3

状態：会話で提示したv0.3の設計案。レビュー前の内容を正本として保存する。レビューで発見した欠落や変更候補は別管理し、ここへ先行反映しない。

## 目的と設計原則

人間の課題・欲求を、Agentが段階的に具体化して利用可能なアプリケーションへ変換する。ユーザーが掌握する対象は目的、期待挙動、構造・契約、最終成果であり、すべての内部活動を確認する必要はない。

| 原則 | 内容 |
|---|---|
| Agent-First | 分析・設計・実装・検証の実務をAgentが担う |
| Human Authority / Human-Gated | 人間が仕様・設計・提供に関する意思決定権を持つ |
| Artifact-Driven / Spec-Driven | 成果物を永続化し、承認済み仕様を根拠に進める |
| Single Source of Truth | 一つの事実・決定事項に一つの正本。複数のViewは許す |
| Information Hiding | 変更され得る知識、設計判断、クラスタ内部の活動を隠蔽する |
| Deep Modules / Deep Workflow | 少数のシンプルな公開契約で十分な内部複雑性を引き受ける |
| Traceability | 要求から実装・検証までの根拠を多対多で追跡する |
| No Implicit Assumptions | 外部から必要な情報をAgentが推測で確定しない |
| Evidence-Based / Verifiable | 可能な限り客観的な証跡で確認する |

MDDは不採用。図や構造化した情報モデルの使用は可。SDDは独立工程ではなく全体思想。手法の名称より解決する課題と入出力に着目する。

## Execution Plane：2領域、5クラスタ、29プロセス

| 領域 | クラスタ | 主入力（上位成果物は累積参照） | 主出力 | 問題 |
|---|---|---|---|---|
| Specification | [C1 Intent Engineering](../clusters/01-intent.md) | Problem / Desire、Business Context | Requirements Specification | 意図の曖昧性 |
| Specification | [C2 Behavior Engineering](../clusters/02-behavior.md) | Requirements Specification、Domain Knowledge、Interaction Context | Application Specification | 仕様の曖昧性 |
| Development | [C3 Structural Engineering](../clusters/03-structural.md) | Application Specification、Design Context、Change Drivers | Software Design Specification | 実現構造の不確定性 |
| Development | [C4 Implementation Engineering](../clusters/04-implementation.md) | Application Specification、Software Design Specification、Implementation Context | Application Candidate、Verification Evidence | 仕様・設計と実装の乖離 |
| Development | [C5 Assurance Engineering](../clusters/05-assurance.md) | Candidate、Evidence、Approved Specifications、Operational Context | Release Candidate、Assurance Report、承認後Application | 実装と利用価値の乖離 |

## データフロー（概略）

以下はv0.3の原案図。Gate 1の現在の承認対象は[Gate 1の承認と仕様成果物](#gate-1の承認と仕様成果物)を参照。

```mermaid
flowchart TD
    A[Problem / Desire] --> C1[Intent Engineering]
    C1 -->|Requirements Specification| C2[Behavior Engineering]
    C2 -->|Application Specification| G1{Gate 1: Specification}
    G1 --> C3[Structural Engineering]
    C3 -->|Software Design Specification| G2{Gate 2: Design}
    G1 --> C4[Implementation Engineering]
    G2 --> C4
    C4 -->|Application Candidate / Verification Evidence| C5[Assurance Engineering]
    G1 --> C5
    G2 --> C5
    C5 -->|Release Candidate / Assurance Report| G3{Gate 3: Acceptance / Release}
    G3 --> D[Application]
```

外部入力要求・上流への変更要求はControl Plane経由。直列なのは成果物と承認の依存関係であり、内部活動の順序を固定するウォーターフォールではない。クラスタ内で分析・具体化・検証・修正を反復する。外部入力が不足すれば依存する処理のみ停止し、独立した作業は継続する。

## 3レビューゲート

Gate 1の「含む／参照」はv0.3原案の表記。確定した承認対象は[Gate 1の承認と仕様成果物](#gate-1の承認と仕様成果物)を参照。

| Gate | 承認対象 | ユーザーが掌握するもの |
|---|---|---|
| 1 Specification | Application Specification（Requirementsを含む／参照） | WHY / WHAT：目的、範囲、業務ルール、状態、利用シナリオ、期待挙動、受け入れ条件 |
| 2 Design | Software Design Specification | HOW：知識の隠蔽、責務、構造、モジュール粒度、公開契約、依存、品質と変更のトレードオフ |
| 3 Acceptance / Release | Release Candidate、Assurance Report | RESULT：動く成果、品質証跡、既知の制限、未検証事項、提供可否 |

通常時C1単体・C4には必須レビューゲートを設けない。外部情報要求や上位への変更要求は例外として発行できる。変更のない承認は再要求しない構想だが、有効性判定の厳密な規則は未定義。

## クラスタ共通インターフェース（概念）

```text
DevelopmentCluster<I, O>
  Input: Upstream Artifacts, External Context
  Internal Process: Discover, Derive, Integrate, Evaluate, Refine
  Output: Primary Artifact, Traceability, Decisions,
          Verification Evidence, External Input Requests
  State: Ready, Running, Blocked, Review Required, Completed
```

クラスタの状態遷移・成果物型・完了条件は概念案。正式なAPI/Schemaや実行アルゴリズムではない。すべてのクラスタが常にEvidenceやDecisionを生成するとの意味ではない。

## Control Plane（横断）

Execution Planeが変換を担当し、Control PlaneがExternal Input Resolution、Human Authority、Review Gate、Decision Management、Artifact Management、Traceability、Change Control、Automated Validationを担当する。能力と権限を分離する。実際の強制にはプロンプトのほか、書き込み制御、CI、権限管理等が必要。

v0.3の段階ではOrchestration Plane / Verification Infrastructureは独立した横断機構としてまだ定義していない。

## 共通情報の区別

| 区別 | 理由 |
|---|---|
| Objective / Capability | 目的と実現手段 |
| Rule / Behavior Example | 一般則と具体例 |
| Command / Event | 要求と既に発生した事実 |
| Semantic Context / Structural Unit | 意味の範囲と実装構造 |
| Responsibility / Module | 責務の違いだけでは分割を正当化できない |
| Acceptance Criterion / Test | 合格条件と検証手段 |
| Test / Evidence | 検証手段と実行結果 |
| Requirement / Design Decision | 要求と実現方法の選択 |

正本から参照・導出して具体化する。Gherkin、Use Case文書、設計図などは必要に応じて人間向けViewとして生成できる。

## レビューで確定したアーキテクチャ

上は比較用のv0.3ベースライン。採用済みの次版向け方針は以下の各本文を参照する。新しい版や全体の承認を意味しない。

- [Control Plane：依頼と回答の正本](../governance/control-plane.md#依頼記録の単位cp-03確定方針)（D-21）
- [Control Plane：変更候補の着手と再承認の振り分け](../governance/control-plane.md#変更候補と再承認の振り分け)（D-33・D-34）
- [Control Plane：受け取る工程による不足の解消確認と再開](../governance/control-plane.md#不足の解消確認と再開)（D-35）
- [Gate 1：C1・C2の独立した正本の対応版を承認](#gate-1の承認と仕様成果物)（D-32）
- [C1：Riskの担当とRequirementsでの受け渡し](../clusters/01-intent.md#riskの担当と受け渡し)（D-31）
- [C2：必要なActorを仕様設計で定義](../clusters/02-behavior.md#actorの配置)（D-28）
- [C2：要求と結果、受け入れ条件と具体例を区別](../clusters/02-behavior.md#interactionと受け入れ条件)（D-29・D-30）
- [C3：知識境界・責務配置・工程中の承認](../clusters/03-structural.md#c3レビュー後の確定方針)（D-22・D-23）
- [C4：検証の分担・候補と証跡の引き渡し](../clusters/04-implementation.md#c4レビュー後の確定方針)（D-24・D-25）
- [C5：提供候補への証跡適用とGate 3への引き渡し](../clusters/05-assurance.md#c5レビュー後の確定方針)（D-26・D-27）

[意思決定台帳](../governance/decisions.md)は採否と理由を記録する。作業手順・例・保留案は[設計レビューの詳細](../design-details/review-details.md)に分ける。

### Gate 1の承認と仕様成果物

[D-32](../governance/decisions.md)で確定。工程ごとに何を入力し何を出力するかを明確にするため、C1のRequirements SpecificationとC2のApplication Specificationは別の正本として扱い、それぞれ版を持つ。

- [C1](../clusters/01-intent.md)は目的・範囲・要求などをRequirements Specificationとして出力する。[C2](../clusters/02-behavior.md)はその特定版と業務知識・利用文脈を入力とし、振る舞い・受け入れ条件をApplication Specificationとして出力する。C1の内容をC2の正本に複製しない。
- 既存のGate 1では、C2が根拠にしたRequirements Specificationの版と、それに対応するApplication Specificationの版を、組として一度に承認する。C1単独の必須ゲートは追加しない。別の版に差し替えた組を、元の組への承認だけで承認済みとは扱わない。
- 後工程は、その組に含まれる承認済みの仕様要素を根拠として参照できる。これは承認対象を定める方針であり、記録形式、再承認・失効・再開の具体的な規則は定めない。
