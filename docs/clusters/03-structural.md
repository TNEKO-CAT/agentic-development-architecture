# C3 — Structural Engineering (v0.3)

この文書はv0.3原案と、[レビュー後の確定方針](#c3レビュー後の確定方針)を分けて記録する。現在の設計作業では確定方針を優先する。

## 公開契約

- Input: Application Specification, Design Context, Change Drivers
- Output: Software Design Specification
- External Inputs: 既存技術環境、外部システムの契約、現実的な変更予定、セキュリティ・性能・運用制約

RDD、ADD、Modular Design、DbC、DDDの設計要素を集約。Information Hiding / Deep Modulesを判断軸とする。責務が違うだけでモジュールを分割しない。目標は理解・利用・変更に関わるシステム全体の複雑性の低減。

## 統合要素（原案）

| 元の概念 | 統合後 | 表現対象 |
|---|---|---|
| RDD Responsibility、DDD責務、ADD責務割当 | Responsibility | 果たすべき役割・保証 |
| RDD Knowledge、DDD状態所有、Information Hiding Secret | Knowledge Ownership | 知識の所有・管理・隠蔽 |
| ADD Architectural Driver、品質属性、設計制約 | Design Driver | 設計判断に影響する要求・制約 |
| 変更理由、CCP、Change Scenario | Change Driver | 変更の理由と設計への影響 |
| ADD Element、Component、Package、Module | Structural Unit | ソフトウェア構造を構成する単位 |
| RDD Collaboration、モジュール間連携 | Collaboration | 構造単位の協調関係 |
| ADD Interface、DbC Contract | Public Contract | 境界外への利用方法と保証 |
| 依存方向、アクセス制約、循環依存禁止 | Dependency Constraint | 許容される依存関係 |
| ADD設計判断、ADR、代替案 | Design Decision | 選択と判断根拠 |

## Knowledge-Centric Decomposition（原案）

Responsibilityから直接Structural Unitを生成せず、必要なKnowledgeとChange Driverを分析する。例えばファイル読込・文字認識・項目抽出を3パッケージに機械的に分けず、形式・認識方式・変更理由を考慮する。変更シナリオは現実の計画や知識を根拠にし、根拠のない将来予測で過剰設計しない。

| 評価軸 | 判断 |
|---|---|
| Knowledge Locality | 知識が複数モジュールへ漏洩していないか |
| Change Locality | 変更が局所化されているか |
| Responsibility Coverage | 必要な責務が欠落していないか |
| Interface Simplicity | 利用者が覚えるべき契約が複雑すぎないか |
| Dependency Complexity | 不必要な依存や仲介が増えていないか |
| Encapsulation | 内部判断を独立して変更できるか |
| Quality Conformance | 品質要求・制約との適合見込み |

境界と公開契約は同時に反復設計する。Semantic Contextとは区別する。Structural UnitはSubsystem、Component、Package、Moduleなどを再帰的な共通抽象で扱う案。実際の言語、実行時、デプロイ単位への対応付けが別途必要。すべての内部要素を承認対象にしない。

## 内部プロセス（v0.3原案、6工程）

| Process | Input | Output |
|---|---|---|
| Responsibility Derivation | Behavior・Rule・Invariant | Responsibility |
| Knowledge Analysis | Responsibility・Domain・技術知識 | Knowledge Ownership |
| Driver Resolution | Quality Requirement・制約・変更要求 | Design Driver、Change Driver |
| Boundary Optimization | Responsibility・Knowledge・Driver | Structural Unit |
| Contract Design | Structural Unit・Collaboration | Public Contract |
| Architecture Evaluation | Structural Unit・Contract・Driver | Dependency Constraint、Design Decision |


## Gate 2 — Design

ユーザーは全体構造・重要な判断、モジュール境界とパッケージ構造、所有・隠蔽する知識、公開契約・依存関係、変更影響とトレードオフを承認する。設計時点の評価は実装時の証明ではない。承認済みの境界内で内部設計をAgentへ委譲する。

## C3レビュー後の確定方針

[D-22・D-23](../governance/decisions.md)で採用した変更。上は比較用のv0.3原案。正式Schemaと実装は未確定で、Gateの数は変えない。

| 順序 | 入力 | 作業と出力 |
|---|---|---|
| 1. 必要な責務と変更理由の整理 | 承認済みApplication Specification（Behavior、Rule、Invariant、Scenario）、Design Context、Change Drivers | 必要な役割・保証を根拠とともに洗い出す。まだ担当を固定しない。Knowledge Ownershipは維持する |
| 2. 知識境界案の作成と仮配置 | 必要な責務、Knowledge Ownership、Change Drivers、Scenario | 同じ変更理由で変わる知識を同じ境界に置く。パッケージ境界候補に主要な責務を仮配置し、シナリオを通して越境する依頼・保証をCollaborationとして抽出する。越境協調はInterfaceで表す |
| 3. 境界の個別承認 | 境界案、変更理由、隠す知識、主要責務の仮配置、越境点、比較した代替案 | 初回の分割、または既に承認した知識境界の新設・分割・統合・知識移管では、ユーザーが境界をレビューし、介入・承認する。対象の境界に依存する確定だけを保留し、独立した作業は続ける |
| 4. 構造設計の確定 | 境界の個別判断、必要な責務、仮配置とCollaboration | 全責務の担当境界と公開契約・依存制約を確定し、仕様上の各責務→担当境界→必要な公開契約（Interfaceと保証）→何を照合すれば設計に適合すると言えるかをSoftware Design Specificationに記録する（具体的な検証資産はC4で扱う）。未割当や矛盾はC3内で解消する |
| 5. Gate 2 | Software Design Specification、境界の個別判断 | 個別判断をやり直さず、設計書への反映と全体整合を承認する。未割当や相反する保証を残したまま通過しない |

候補段階では境界・責務配置・公開契約をC3内部で反復できる。通常の確定成果物の依存は非循環とし、境界と公開契約は相互を先行の確定入力にせず、設計書に一式として出力する。既決の境界を変える場合は境界の判断へ差し戻し、仕様上の要求や受け入れ条件に不足・変更があれば該当する上流工程に戻す。単なる改名や境界内の詳細配置は、新規の境界承認を必要としない。

請求書の例では通知依頼の受付までを保証する。コールバック等は引数・型で表現できるが、この契約では呼ばれ方を保証しない。コメントによる補足は可とし、それだけで保証を追加しない。

[C4](04-implementation.md#c3からの引き渡し)は設計書の対応を実装・作業計画・検証に引き継ぐ。未割当や越境責務の変更を実装側だけで決めない。
