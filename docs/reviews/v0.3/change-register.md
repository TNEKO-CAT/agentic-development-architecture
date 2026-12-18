# v0.3 — 変更候補台帳

初回回答のREV番号を維持し、[追加レビュー](user-feedback.md)の判断を反映した。v0.3ベースラインは変更していない。「方針確定」は明示された範囲に限る。「提案」はユーザーによる採否未確認。

| ID | 対象 | 内容 | 状態 |
|---|---|---|---|
| REV-01 | Control Plane | 外部依頼と回答の一律管理、個別決定と成果物承認の分離 | 方針確定（D-07・17・19） |
| REV-02 | Control Plane | External Inputの4種類を区別し、通常は対話不要で回答。発行時に1依頼1ファイルへ分け、依頼と結果を記録 | 方針確定（D-14・17・20・21）。正式Schema、回答・差し戻しの詳細は未決 |
| REV-03 | Control Plane | 共通Requestと5種類の要求行為 | 分類確定（D-18）。正式Schemaは未決 |
| REV-04 | Structural | KnowledgeとOwnershipの分離 | 不採用。Knowledge Ownershipを維持（D-15） |
| REV-05 | Structural | Knowledge Ownershipの候補とBehavior由来の責務を照合し、配置とCollaborationを導出 | 提案（D-08・15、GAP-04〜06） |
| REV-06 | Structural | Knowledgeに対するユーザー介入点 | ユーザー要求／具体設計は提案 |
| REV-07 | Project Management | WBS、Work Package、Task Breakdown等の既存PM用語 | 方針確定、採用する型は未決 |
| REV-08 | Orchestration | 横断Orchestration Plane | 未決。設計手法完成後のPM連携という意見あり（UF-16） |
| REV-09 | Verification | MethodとExecutable Artifactを必須とし、非自動検証を仕様側へ | 方針確定、詳細未決 |
| REV-10 | Verification | 差し替え可能なVerification Adapter、要件から共用環境を導く案 | 交換可能性は方針確定。具体化は提案（UF-17の対応は推定） |
| REV-11 | Verification | Evidenceのバージョン対応・構造化 | 提案 |
| REV-12 | Implementation | 通常時の必須人間レビューを不要にする | 方針確定 |
| REV-13 | Assurance | Evidence Assessmentを中心とした再構成 | 不足を該当工程に戻す方針は確定（D-16）。再構成の詳細は提案 |
| REV-14 | Assurance | Release Policy | 提案 |
| REV-15 | Assurance | Verificationと外部Evaluationの分離 | 自動検証限定は方針確定、評価モデルは提案 |
| REV-16 | Information Model | 期待結果と受け入れ条件の対応、Public Contractに含める副作用の範囲 | UF-13〜14への対応案あり。他の統合概念も引き続き検討 |

詳細：[対応案](proposals.md)、[ユーザーレビュー](user-feedback.md)、[意味・粒度の監査](concept-audit.md)、[既知の欠落](known-gaps.md)。

次版の変更で採否・理由・関連GAP・影響範囲を記録する。回答側の提案をユーザー承認済みと読み替えない。
