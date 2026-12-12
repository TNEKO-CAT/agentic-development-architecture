# 設計の出発点（版番号付与前）

## 問題意識

ユーザーはBDD・DDDによる開発者とステークホルダーの認識統一、TDDによる挙動の検証がLLMを活用した開発と相性が良いと考えた。実装能力ではなく、仕様をAgentとともに振る舞いへブレイクダウンする過程と、パッケージ・モジュール分割への人間の設計介入を改善したい。

DDDを使用しても分割粒度への効果は十分ではなかった。意味の境界（Bounded Context）と実装構造の境界は同じではない。Responsibility-Driven Design（RDD）で責務・協調関係を分析しても、責務一つをモジュール一つにする理由にはならない。

## 検討した手法と判断

| 手法 | 期待された役割 | 判断 |
|---|---|---|
| BDD | 外部から観測可能な振る舞い・合意形成 | 中核にする |
| DDD | ドメイン知識、意味、用語、業務ルール、整合性境界 | 中核にする。物理構造への機械的な対応付けはしない |
| TDD | テストを先行させた設計・実装と反復検証 | 中核にする |
| GORE / Requirements Engineering | 欲求から目標・要求・阻害要因を導く | 補完候補 |
| Use-Case Driven Development | 利用目的・正常／代替／例外フローを発見 | 補完候補 |
| Event Modeling | 操作・命令・発生事実・時系列と情報の流れを分析 | 補完候補 |
| RDD | 振る舞いから責務・協調を導出 | 構造設計の候補 |
| ADD（Attribute-Driven Design） | 品質属性・制約から構造を段階的に設計 | 構造設計の候補 |
| Modular Design | モジュール境界・粒度を決定 | ユーザーが採用を明示 |
| Information Hiding（Parnas） | 変更され得る知識・設計判断を隠蔽 | ユーザーが採用を明示 |
| Deep Modules（Ousterhout） | 公開契約の複雑さに比して多くの内部複雑性を隠蔽 | ユーザーが採用を明示 |
| MDD（Model-Driven Development） | モデルを中心とした開発 | ユーザーが不採用を明示。図や構造化モデルの使用は禁止しない |
| ATDD / DbC | 受け入れ条件・契約 | 補完候補 |
| SDD | 仕様を根拠とする全体的な進行 | 横断思想の候補 |
| PBT / Contract Testing / Mutation Testing / Fitness Functions | 不変条件・境界・検出力・構造制約の自動検証 | 補助手法の候補 |
| ADR / Docs as Code | 判断理由・知識の永続化 | 補助手法の候補 |

参考となる思想：David L. Parnas, *On the Criteria To Be Used in Decomposing Systems into Modules* (1972)、John Ousterhout, *A Philosophy of Software Design*、Rebecca Wirfs-Brock / Alan McKean, *Object Design: Roles, Responsibilities, and Collaborations*、Humberto Cervantes / Rick Kazman, *Designing Software Architectures: A Practical Approach*。

## 初期の設計上の区別

- Semantic Boundary：モデルの意味が成立する範囲（DDD）。
- Responsibility Boundary：役割・協調関係（RDD）。
- Module Boundary：知識の隠蔽と変更の局所化を目的とする実装構造（Modular Design、ADD）。

処理の順序や責務の数ではなく、何を知らなくて済むか、どの変更を境界内に閉じ込められるかで分割を判断する。過剰分割は公開契約・依存関係・認知負荷を増加させる。設計はユーザーが介入できる抽象度で表現し、内部実装はAgentへ委譲する。

## 次に求めたこと

「課題・欲求」を入力、「アプリケーション」を出力とし、手法を入出力で接続する。工程境界でレビューできる内容と、不足する入力・工程を明示する。
