# v0.3 — 既知の設計欠落

状態：未修正。現行の入出力を復元して見つかった13項目。番号はレビュー時のものを維持する。図の橙色破線は未定義接続・復元した関係・反復であり、承認済みの新しい設計ではない。

| ID | クラスタ | 問題 |
|---|---|---|
| GAP-01 | Intent | Riskの生成プロセスが定義されていない |
| GAP-02 | Behavior | Actorを入力として使用するが生成元がない |
| GAP-03 | Behavior | InteractionがCommand、Query、ユーザー操作等をどう区別するか未定義 |
| GAP-04 | Structural | Collaborationの生成元が存在しない |
| GAP-05 | Structural | Knowledge中心の思想に対してResponsibilityが先行している |
| GAP-06 | Structural | Structural UnitとPublic Contractの相互依存が入出力表に十分反映されていない |
| GAP-07 | Implementation | Work Unit間の依存関係・並列実行条件が定義されていない |
| GAP-08 | Implementation | Verification Obligationが実行可能性を保証していない |
| GAP-09 | Implementation | Evidenceと最終実装バージョンの対応が未定義 |
| GAP-10 | Implementation | ビルド成果物の生成元が明示されていない |
| GAP-11 | Assurance | C4との検証範囲の重複 |
| GAP-12 | Assurance | Assurance Reportの生成プロセスが存在しない |
| GAP-13 | Assurance | 自動検証と外部評価が区別されていない |

参照：[現行データフロー図（HTML）](dataflow.html)、[現行ベースライン](../../architecture/overview.md)。

修正するときは、変更理由、解消したGAP、依存する成果物、影響範囲、レビュー／承認記録を残す。GAPの状態を変える前に実際の入出力が接続されているか確認する。
