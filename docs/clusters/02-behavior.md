# C2 — Behavior Engineering (v0.3)

[Actorの配置](#actorの配置)と[Interaction・受け入れ条件の確定方針](#interactionと受け入れ条件)はv0.3原案より優先する。

## 公開契約

- Input: Requirements Specification（C1の正本の特定版）, Domain Knowledge, Interaction Context
- Output: Application Specification
- C1のRequirementsに記録された[Risk](01-intent.md#riskの担当と受け渡し)のうち、挙動や受け入れ条件に関わるものを参照する。
- External Inputs: 現実の業務ルール、用語の意味、状態遷移の許可条件、例外判断、UI / UXに関する製品判断

Use Case、DDD、BDD、ATDDの受け入れ条件、Event Modeling、Specification by Example、Example Mapping、必要に応じUXを集約する。BDD AutomationはC4へ。

## 統合要素（原案）

| 元の概念 | 統合後 | 表現対象 |
|---|---|---|
| Use Case Actor、DDD業務上の主体 | Actor | 業務・システムにおいて行動する主体 |
| Ubiquitous Language、Domain Concept | Concept | 共通の意味を持つドメイン概念 |
| Business Rule、Example Mapping Rule | Rule | 業務上の判断規則 |
| DDD Invariant、BDDの常に成立すべき条件 | Invariant | 有効な状態において維持する条件 |
| Use Case Action、BDD When、Event Modeling Command | Interaction | システムの反応を引き起こす相互作用 |
| DDD Lifecycle、Event Modelingの状態変化 | State / Transition | 状態と変化条件 |
| Use Case基本・代替・例外フロー | Scenario | 目的達成に向けた一連の相互作用 |
| BDD Given/When/Then、SbE Example | Behavior Example | 条件下での具体的な挙動 |
| Domain Event、発生した業務上の事実 | Event | 既に発生した意味ある事象 |
| BDD期待結果、ATDD Acceptance Criteria | Acceptance Criterion | 挙動・機能の受け入れ条件 |
| Bounded Context、用語の適用範囲 | Semantic Context | 意味やモデルが成立する範囲 |
| Example Mapping Question | External Input Request | 外部への未確定情報の解決要求 |

Ruleは一般則、Behavior Exampleは具体例。例えばRULE-001「承認済み請求書は編集できない」を正本とし、SCENARIO-001とBEH-001はそれを参照する。編集を拒否し、値を保持する例を生成する。異なる文書で規則を個別に管理しない。

## 内部プロセス（6）

| Process | Input | Output |
|---|---|---|
| Semantic Discovery | Requirements・外部業務知識 | Concept、Rule、Invariant、Semantic Context |
| Interaction Discovery | Capability・利用環境・定義済みのActor（該当する場合） | Interaction、Scenario |
| Lifecycle Resolution | Concept・Rule・Scenario | State、Transition、Event |
| Behavior Derivation | Interaction・State・Rule | Behavior Example |
| Acceptance Definition | Capabilityの対象範囲、該当するRule、Invariant、Quality Requirement（Behavior Exampleは照合に用いる） | Acceptance Criterion |
| Consistency Analysis | 上記すべて | 矛盾・欠落・External Input Request |

状態・挙動から新しい業務ルールが必要になればSemantic Discoveryへ戻る。Commandは要求、Eventは発生事実として区別する。

## Gate 1 — Specification

Application SpecificationはC2の独立した正本であり、根拠にしたC1のRequirements Specificationの版を参照する。[Gate 1](../architecture/overview.md#gate-1の承認と仕様成果物)ではこの対応版の組を一度に承認する（D-32）。

| レビュー対象 | 確認すること |
|---|---|
| Objective / Capability | なぜ、何を作るか |
| Concept / Rule | 扱う世界と業務上の判断基準 |
| Scenario / Interaction | どの要求を受け、どの結果や状態変化が生じるか |
| State / Behavior | どの条件でどう振る舞うか |
| Acceptance Criterion | 対象範囲に対して何を満たすべきか |

内部パッケージ・技術選択はまだ承認対象ではない。

## Actorの配置

[D-28](../governance/decisions.md)で確定。ActorはC2の仕様要素として残す。C1のRequirements SpecificationにあるStakeholderと利用文脈を根拠に、誰・何が関わるかによって権限・挙動・外部との契約が変わる場合に、C2の仕様設計でActorを定義し、Application Specificationの該当するScenarioやInteractionに対応付ける。StakeholderをすべてActorに変換せず、外部システムも必要に応じて扱う。

ActorはC1やC2への必須の事前入力でも、独立した成果物でもない。Actorを区別する必要のない挙動には要求しない。必要なのに確定できない場合は不要と扱わず、根拠を確認し、必要なら外部入力を求める。Interaction DiscoveryはC2で定義したActorが該当する場合のみ参照する。

## Interactionと受け入れ条件

[D-29・D-30](../governance/decisions.md)で確定。どちらもApplication Specificationに定め、後工程で意味を推測して補わない。

- **Interactionと結果（D-29）**：C2は何を要求したかと、その要求に対して何が起きたかを区別する。参照要求と状態変更要求の違いが挙動に関わる場合は仕様に明示する。Eventは既に起きた事実を表し、変更要求があっただけで更新が成立したとはしない。例えば、承認済み請求書への編集要求を拒否した場合、拒否は結果だが更新は起きない。
- **Acceptance CriterionとBehavior Example（D-30）**：C2が、対象範囲で満たす条件と、その条件を具体化した例を同じ仕様書に区別して記す。条件は該当するRule等を参照し、規則の正本を複製しない。例は条件を説明・照合するために使い、条件の正本や検証証跡にはしない。金額変更を拒否した一例と、編集全般を拒否して内容を維持する条件とは別である。
- **後工程への引き渡し**：[C3](03-structural.md#c3レビュー後の確定方針)は仕様上の要求・結果と条件を必要な公開契約や適合の観点に反映し、[C4](04-implementation.md#c4レビュー後の確定方針)は承認済み仕様・設計を根拠に検証する。仕様の意味や条件に不足があればC2へ戻し、条件は明確だが検証が不足する場合はC4で扱う。既存のゲートと承認の分担は変えない。
