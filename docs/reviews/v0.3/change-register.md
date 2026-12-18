# v0.3 — 変更候補台帳

初回回答のREV番号を維持し、[追加レビュー](user-feedback.md)の判断を反映した。v0.3原案を履歴として保持し、承認済みの変更は関連する現行設計に区別して記載する。「方針確定」は明示された範囲に限る。「提案」はユーザーによる採否未確認。

| ID | 対象 | 内容 | 状態 |
|---|---|---|---|
| REV-01 | Control Plane | 外部依頼と回答の一律管理、個別決定と成果物承認の分離 | 方針確定（D-07・17・19） |
| REV-02 | Control Plane | External Inputの4種類を区別し、通常は対話不要で回答。発行時に1依頼1ファイルへ分け、依頼と結果を記録 | 方針確定（D-14・17・20・21）。[変更と再承認、不足の解消確認](../../governance/control-plane.md#変更候補と再承認の振り分け)はD-33〜35で確定。正式Schemaと詳細な判定・状態遷移は別途 |
| REV-03 | Control Plane | 共通Requestと5種類の要求行為 | 分類確定（D-18）。正式Schemaは未決 |
| REV-04 | Structural | KnowledgeとOwnershipの分離 | 不採用。Knowledge Ownershipを維持（D-15） |
| REV-05 | Structural | Knowledge Ownershipの候補とBehavior由来の責務を照合し、配置とCollaborationを導出 | 採用・設計反映（D-22、GAP-04〜06） |
| REV-06 | Structural | Knowledgeに対するユーザー介入点 | 採用・設計反映。C3工程内の境界判断とGate 2の全体承認を区別（D-23） |
| REV-07 | Project Management | WBS、Work Package、Task Breakdown等の既存PM用語 | 方針確定、採用する型は未決 |
| REV-08 | Orchestration | 横断Orchestration Plane | 本体には導入しない。設計手法の完成後に接続する。配置は未決（UF-16を参照） |
| REV-09 | Verification | MethodとExecutable Artifactを必須とし、非自動検証を仕様側へ | 方針確定。C2・C3の判定根拠とC4の検証設計を分離（D-10・24）、実行手順は未決 |
| REV-10 | Verification | 差し替え可能なVerification Adapter、要件から共用環境を導く案 | 交換可能性は方針確定。具体化は提案（UF-17の対応は推定） |
| REV-11 | Verification | Evidenceの対象版への対応と再利用 | 方針確定（D-24・25）。Schema・詳細失効とリリース時の全件チェックは未決 |
| REV-12 | Implementation | 通常時の必須人間レビューを不要にする | 方針確定 |
| REV-13 | Assurance | Evidence Assessmentを中心とした再構成 | C4の証跡の適用可否、提供固有の確認、Reportの生成責任を確定（D-16・26・27）。手順は未決 |
| REV-14 | Assurance | Release Policy | 提案 |
| REV-15 | Assurance | Verificationと外部Evaluationの分離 | 機械検証の証跡・外部Evaluation・未確認事項を区別（D-27）。詳細な評価モデルは未決 |
| REV-16 | Information Model | 期待結果と受け入れ条件の対応、Public Contractに含める副作用の範囲 | 請求書通知の保証と通常の非循環依存は確定（UF-21、D-22）。Actorは必要時にC2で定義（D-28）。C2のInteractionと受け入れ条件の正本を確定（UF-25、D-29・D-30）。Riskの生成と受け渡しを明確化（D-31）。細分類・対応表・記法は後段 |

詳細：[対応案](proposals.md)、[ユーザーレビュー](user-feedback.md)、[意味・粒度の監査](concept-audit.md)、[既知の欠落](known-gaps.md)。

次版の変更で採否・理由・関連GAP・影響範囲を記録する。回答側の提案をユーザー承認済みと読み替えない。
