# C3 — Structural Engineering (v0.3)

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

## 内部プロセス（6）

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
