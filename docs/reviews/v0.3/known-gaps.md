# v0.3 — 既知の設計欠落

v0.3原案の入出力を復元して見つかった13項目。設計で対応した項目は下記に区別して記載し、実装での確認とは分ける。番号はレビュー時のものを維持する。図の橙色破線は未定義接続・復元した関係・反復であり、承認済みの新しい設計ではない。

| ID | クラスタ | 問題 |
|---|---|---|
| GAP-01 | Intent | 設計上対応：C1の既存工程で要求上のRiskを特定し、Requirements Specificationの一部としてC2へ渡す（D-31） |
| GAP-02 | Behavior | 設計上対応：Actorは必要な場合にC2で定義し、Application Specificationに置く（D-28）。C1からの必須入力ではない |
| GAP-03 | Behavior | 設計上対応：C2仕様で要求と結果・発生事実を区別し、挙動に関わる参照要求と変更要求を区別（D-29）。細分類と記法は後段 |
| GAP-04 | Structural | 原案にCollaborationの生成元なし。設計上対応：C3で境界をまたぐシナリオと責務の仮配置から抽出し、Interfaceへ反映（D-22） |
| GAP-05 | Structural | 原案では責務と知識の順序が不明瞭。設計上対応：必要な責務の洗い出しと、変更理由に基づく境界案への責務配置を区別（D-22） |
| GAP-06 | Structural | 原案ではStructural UnitとPublic Contractの相互依存が不明瞭。設計上対応：境界候補・責務・契約をC3の内部で照合し、承認済みの一式を出力（D-22・D-23） |
| GAP-07 | Implementation | Work Unit間の依存関係・並列実行条件は、設計本体の後でPM／Orchestrationへ接続するときに扱う |
| GAP-08 | Implementation | 設計上の責務を明確化：C4が自動判定できる検証資産を生成（D-24）。実行可能性を担保する具体手順は未決 |
| GAP-09 | Implementation | 設計上の契約を明確化：証跡から検証対象と版、関連実行条件、判定根拠、検証資産をたどれるようにする（D-24・25）。識別方法と細かな失効規則は未決 |
| GAP-10 | Implementation | 設計上対応：C4が最終ソースとビルド定義からApplication Candidateを生成し、C5のRelease Candidateからその元候補の版を参照する（D-24〜27）。ビルド・配布の具体手順は別途 |
| GAP-11 | Assurance | 設計上対応：C4が仕様・設計への適合性の証跡を生成し、C5は提供候補への適用評価と提供固有の確認を担当（D-26） |
| GAP-12 | Assurance | 設計上の生成責任を明確化：C5が提供候補の版に対応したAssurance Reportを作成しGate 3へ渡す（D-27）。内部手順は未決 |
| GAP-13 | Assurance | 設計上対応：Reportで機械検証の証跡と外部Evaluationを区別し、評価がなければ未評価（D-27） |

参照：[C3の確定方針](../../clusters/03-structural.md#c3レビュー後の確定方針)、[原案のデータフロー図（HTML）](dataflow.html)、[現行ベースライン](../../architecture/overview.md)。

修正するときは、変更理由、解消したGAP、依存する成果物、影響範囲、レビュー／承認記録を残す。GAPの状態を変える前に実際の入出力が接続されているか確認する。
