# v0.3 — 変更候補台帳

初回回答のREV番号を維持し、[追加レビュー](user-feedback.md)の判断を反映した。v0.3ベースラインは変更していない。「方針確定」は明示された範囲に限る。「提案」はユーザーによる採否未確認。

| ID | 対象 | 内容 | 状態 |
|---|---|---|---|
| REV-01 | Control Plane | 外部入力要求・回答・すべての承認事項の構造化 | 方針確定、詳細未決 |
| REV-02 | Control Plane | External Inputの中でQuestion、Information Gap、Request、Responseを区別 | 方針確定（D-14）。発行・解決の詳細未決 |
| REV-03 | Control Plane | Human Interaction Requestの共通化 | 提案 |
| REV-04 | Structural | KnowledgeとOwnershipの分離 | 不採用。Knowledge Ownershipを維持（D-15） |
| REV-05 | Structural | Knowledge Boundaryを中心とした責務配置 | 提案（知識中心の方針はユーザー支持） |
| REV-06 | Structural | Knowledgeに対するユーザー介入点 | ユーザー要求／具体設計は提案 |
| REV-07 | Project Management | WBS、Work Package、Task Breakdown等の既存PM用語 | 方針確定、採用する型は未決 |
| REV-08 | Orchestration | 横断Orchestration Plane | 未決。設計手法完成後のPM連携という意見あり（UF-16） |
| REV-09 | Verification | MethodとExecutable Artifactを必須とし、非自動検証を仕様側へ | 方針確定、詳細未決 |
| REV-10 | Verification | 差し替え可能なVerification Adapter | 交換可能性は方針確定、Adapterは提案 |
| REV-11 | Verification | Evidenceのバージョン対応・構造化 | 提案 |
| REV-12 | Implementation | 通常時の必須人間レビューを不要にする | 方針確定 |
| REV-13 | Assurance | Evidence Assessmentを中心とした再構成 | 不足を該当工程に戻す方針は確定（D-16）。再構成の詳細は提案 |
| REV-14 | Assurance | Release Policy | 提案 |
| REV-15 | Assurance | Verificationと外部Evaluationの分離 | 自動検証限定は方針確定、評価モデルは提案 |
| REV-16 | Information Model | 意味・粒度の異なる統合概念の再検討 | 未対応 |

詳細：[対応案](proposals.md)、[ユーザーレビュー](user-feedback.md)、[意味・粒度の監査](concept-audit.md)、[既知の欠落](known-gaps.md)。

次版の変更で採否・理由・関連GAP・影響範囲を記録する。回答側の提案をユーザー承認済みと読み替えない。
