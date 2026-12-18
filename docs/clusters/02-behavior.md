# C2 — Behavior Engineering (v0.3)

[レビュー後のActorの確定方針](#actorの配置)はv0.3原案より優先する。

## 公開契約

- Input: Requirements Specification, Domain Knowledge, Interaction Context
- Output: Application Specification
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
| Interaction Discovery | Capability・Actor・利用環境 | Interaction、Scenario |
| Lifecycle Resolution | Concept・Rule・Scenario | State、Transition、Event |
| Behavior Derivation | Interaction・State・Rule | Behavior Example |
| Acceptance Definition | Behavior・Quality Requirement | Acceptance Criterion |
| Consistency Analysis | 上記すべて | 矛盾・欠落・External Input Request |

状態・挙動から新しい業務ルールが必要になればSemantic Discoveryへ戻る。Commandは要求、Eventは発生事実として区別する。

## Gate 1 — Specification

| レビュー対象 | 確認すること |
|---|---|
| Objective / Capability | なぜ、何を作るか |
| Concept / Rule | 扱う世界と業務上の判断基準 |
| Scenario / Interaction | どう利用するか |
| State / Behavior | どの条件でどう振る舞うか |
| Acceptance Criterion | 何をもって正しいとするか |

内部パッケージ・技術選択はまだ承認対象ではない。

## Actorの配置

[D-28](../governance/decisions.md)で確定。ActorはC2の仕様要素として残す。C1のRequirements SpecificationにあるStakeholderと利用文脈を根拠に、誰・何が関わるかによって権限・挙動・外部との契約が変わる場合に、C2の仕様設計でActorを定義し、Application Specificationの該当するScenarioやInteractionに対応付ける。StakeholderをすべてActorに変換せず、外部システムも必要に応じて扱う。

ActorはC1やC2への必須の事前入力でも、独立した成果物でもない。Actorを区別する必要のない挙動には要求しない。必要なのに確定できない場合は不要と扱わず、根拠を確認し、必要なら外部入力を求める。原案のInteraction DiscoveryにあるActorはC2で定義した場合のみ参照する。
