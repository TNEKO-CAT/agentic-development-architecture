# 現行アーキテクチャ v0.4

ユーザーは `bd98335588ef12d28719c44f344186ac004653fa` の概念設計を **v0.4** として承認した。承認対象はD-01〜35を反映したC1〜C5の成果物と依存、3つのGate、Control Plane、および[工程間の通し確認](../reviews/v0.3/integration-check.md)である。PM／Orchestrationの接続、リリース条件、正式Schema、実装は[後続の対象](../../HANDOFF.md#4-後続の詳細設計)とする。比較用の[v0.3原案図](../reviews/v0.3/dataflow.html)は別に残す。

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

## 工程間の入出力

仕様領域のC1・C2と、開発領域のC3〜C5で構成する。上位成果物は直前の工程から受け取るものだけに限らず、必要な版を参照する。

| 工程 | 主入力と生成元 | 主出力と受け取り先 |
|---|---|---|
| [C1 Intent Engineering](../clusters/01-intent.md) | Problem / Desire、Business Context | Requirements Specificationの版 → C2。Gate 1では対応するC2の版と一緒に承認する |
| [C2 Behavior Engineering](../clusters/02-behavior.md) | C1のRequirements Specificationの特定版、業務知識、利用文脈 | C1の参照版を明示したApplication Specification → Gate 1 |
| [C3 Structural Engineering](../clusters/03-structural.md) | Gate 1で承認したC1・C2の対応版、Design Context（現実の変更予定や制約など） | 責務配置・公開契約・依存関係と適合の観点を記したSoftware Design Specification → Gate 2 |
| [C4 Implementation Engineering](../clusters/04-implementation.md) | Gate 1の承認済み仕様、Gate 2の承認済み設計、Implementation Context | Application Candidateの版と、対象版・判定根拠・検証資産・関連実行条件をたどれるVerification Evidence → C5 |
| [C5 Assurance Engineering](../clusters/05-assurance.md) | C4の候補と証跡、Gate 1の承認済み仕様、Gate 2の承認済み設計、配布・運用の前提 | 元のC4候補の版をたどれるRelease Candidateと、その提供候補版に対応するAssurance Report → Gate 3。提供承認と必要な提供権限を得た後にApplicationを提供する |

外部前提は、それを必要とする工程が利用できる根拠を確認し、不足していれば[Control Plane](../governance/control-plane.md)を通じて要求する。

## データフロー（通常経路）

```mermaid
flowchart TD
    P["Problem / Desire・Business Context"] --> C1["C1 Intent Engineering"]
    C1 -->|Requirements Specificationの特定版| C2["C2 Behavior Engineering"]
    C1 -->|C2が参照したRequirementsの版| G1{"Gate 1：対応版の組を承認"}
    C2 -->|Application Specificationの対応版| G1
    G1 -->|承認済み仕様の対応版| C3["C3 Structural Engineering"]
    C3 -->|Software Design Specificationの版| G2{"Gate 2：構造設計を承認"}
    G1 -->|承認済み仕様の対応版| C4["C4 Implementation Engineering"]
    G2 -->|承認済み設計の版| C4
    C4 -->|Application Candidateの版とVerification Evidence| C5["C5 Assurance Engineering"]
    G1 -->|承認済み仕様の対応版| C5
    G2 -->|承認済み設計の版| C5
    C5 -->|Release Candidateの版と対応するAssurance Report| G3{"Gate 3：対象版の提供可否を承認"}
    G3 -->|提供承認| DEL["C5 Delivery"]
    DEL --> APP["Application"]
```

矢印は確定成果物と承認の依存関係を表す。通常依存は非循環であり、工程内での反復を妨げない。差し戻しは次の例外経路に分ける。

**差し戻しと再開（D-33〜35）**：不足を見つけた工程からControl Planeを通じて生成元へ戻す。生成元が根拠とともに再提出し、受け取る工程が不足の解消を確認する。Control Planeが必要な版・既存承認・依頼結果を照合し、該当処理だけ再開可能にする。[変更候補と再承認](../governance/control-plane.md#変更候補と再承認の振り分け) ／ [不足の解消確認と再開](../governance/control-plane.md#不足の解消確認と再開)

## 3レビューゲート

| Gate | 承認対象 | ユーザーが掌握するもの |
|---|---|---|
| 1 Specification | [C1のRequirementsの版と、対応するC2のApplication Specificationの版の組](#gate-1の承認と仕様成果物) | WHY / WHAT：目的、範囲、業務ルール、状態、利用シナリオ、期待挙動、受け入れ条件 |
| 2 Design | Software Design Specificationの対象版 | HOW：知識の隠蔽、責務、構造、モジュール粒度、公開契約、依存、品質と変更のトレードオフ |
| 3 Acceptance / Release | Release Candidateの対象版と、その版に対応するAssurance Report | RESULT：動く成果、品質証跡、既知の制限、未検証事項、提供可否 |

C1単独・C4には通常の必須ゲートを設けない。初回または承認済み境界の変更時のC3工程内の個別承認（D-23）は、Gate 2の全体承認と区別する。承認を維持できる条件と再承認は[D-34](../governance/control-plane.md#変更候補と再承認の振り分け)に従う。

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

PM／Orchestrationの導入は本体の設計を終えた後の接続工程で扱う。Orchestration PlaneやVerification Infrastructureは、現時点では独立した横断機構として定義しない。後続のため、ここでは成果物と承認の依存関係を明示する。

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

上の入出力と通し図には採用済みの方針を反映した。各方針の確定範囲は以下の本文を参照する。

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
