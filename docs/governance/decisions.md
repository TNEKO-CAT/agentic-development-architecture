# 意思決定台帳 — 引き継ぎ時点

この台帳はユーザーの明示的な方針・設計要求と、現行の作業ベースラインを区別する。実装規約や承認Schemaの確定を意味しない。IDは引き継ぎのため新規付与したもの。判断の経緯は [origin](../history/origin.md)、[v0.1](../history/v0.1.md)、[v0.2](../history/v0.2.md)、[最新レビュー](../reviews/v0.3/user-feedback.md) に保存する。

## 明示された方針・要求

| ID | 内容 | 理由／由来 |
|---|---|---|
| D-01 | Agent-Firstかつユーザーが掌握・制御可能な開発方法論を構築する | 実装だけでなく仕様・設計への介入を可能にする |
| D-02 | Modular Design、Information Hiding、Deep Modulesを採用する | 凝集、変更の局所化、モジュール粒度、認知負荷を設計する |
| D-03 | MDDを不採用とする | 今回の設計課題に対する採用手法から明示的に除外 |
| D-04 | 工程・クラスタを入出力で定義し、欠落を明示する | 成果物を境界として制御・レビューできるようにする |
| D-05 | レビューコストを削減し、内部の反復・分解は原則Agentへ委譲する | 11工程を逐一承認すると開発速度を損なう |
| D-06 | 外部から必要な情報はAgentが推測で補完せず要求する | 根拠のない仕様・事実の確定を防ぐ |
| D-07 | 外部入力要求・回答・あらゆる承認事項を構造化する | 将来のWebダッシュボードで機械的に処理する |
| D-08 | Knowledge中心の設計を重視し、ユーザーが知識境界に介入できるようにする | 変更・凝集の単位を掌握し、責務配置はAgentに委譲したい |
| D-09 | 作業分解・管理には既存Project Management用語を用い、安全な並列性を重視する | Task Breakdown、Work Package等を活用。配置は未決 |
| D-10 | Verificationは自動実行可能な手法とその実行物を成果物に含め、言語固有部分は交換可能とする | ハーネス化できない条件は仕様等として扱い、Verificationとは呼ばない |
| D-11 | Implementation Engineeringに通常時の必須人間レビューを設けない | Test / Evidenceをレビュー資産とする。例外は適切な上位判断へ戻す設計が必要 |
| D-12 | Information Architecture等の厳密化は現行レビュー対応後に行う | 先に要素統合、入出力、各クラスタの設計を詰める |
| D-13 | Gitで設計を保守し、Codexへ引き継ぐ | 会話コンテキストへの依存を減らし判断経緯を追跡する |
| D-14 | Question、Information Gap、Request、ResponseをExternal Inputの4種類として区別する | UF-12。共通の分類を維持する。D-06の外部照会条件は維持し、共通型の採否は保留 |
| D-15 | C3のKnowledge Ownershipを維持し、KnowledgeとOwnershipの独立要素への分離案は不採用 | UF-15。分離そのものに価値を認めないため。D-08の境界への介入や責務配置の手順は未決 |
| D-16 | 不足を検出したら該当工程に差し戻し、適切なフローで補う | UF-18。不足を発見した場所で上位判断を代行しない。個別の差し戻し経路や提供ポリシーは未決 |
| D-17 | External Inputの永続管理は外部に発行した全Requestと対応するResponseを対象にする | CP-01 B。重要度をLLMに判定させると記録範囲が揺れるため。内部で解決したQuestion・Information Gapは個別登録しない。成果物の根拠追跡は維持 |
| D-18 | 共通のRequestにInformation、Decision、Approval、Change、Evaluationの5種類を設ける | CP-02 B。共通管理と求める行為の区別を両立する。正式Schemaは未決 |
| D-19 | 個別のDecisionはその対象範囲で確定する。反映後の成果物全体は既存Gateで承認する | CP-04 C。同じ判断を繰り返さず、対象版への反映と全体整合性を確認する |
| D-20 | 通常の回答はAIとの対話セッションを必要とせず、各依頼に直接回答できるようにする | CP-03。連続して判断できるようにする。回答の多重度、双方向の差し戻し方法は未決 |

D-08〜11の具体的な工程・型・実行方式の採否は [変更候補台帳](../reviews/v0.3/change-register.md) を参照する。D-12は当面の進行順序であり、将来の情報モデル設計を禁止するものではない。

## 作業ベースライン（全詳細の承認を意味しない）

- v0.3の2領域、5クラスタ、29プロセス、3レビューゲート、Control Planeを現行設計案として保持する。
- SDDを全体思想、BDD / DDD / RDD / ADD / Modular Design / TDD等を統合元として扱う。
- SSOT、Traceability、Artifact-Driven、Human Authority、Evidence-Based、Deep Workflowを維持する設計案。
- 最新レビューで指摘した問題は未修正。Orchestration Plane、Verification Infrastructure、Knowledge Boundaryの具体的な順序と介入方法は提案。Requestの分類はD-18で決定し、具体的な型は未定義。

次に新たな方針・採否が決まった場合は台帳と関連仕様を更新し、Gitコミットに判断理由と参照IDを残す。既存の判断を覆す場合は上書きだけで済ませず、変更理由と影響を記録する。
