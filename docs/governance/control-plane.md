# Control Plane (v0.3)

## External Input Resolution — 必須原則

**外部から取得しなければ確定できない情報をAgentが生成してはならない。不足を検出し、必要な情報を要求する。** ユーザーが採用を明示した原則。許可された情報源で確認できる情報は根拠を記録して取得する。すでに提供された情報や論理的に導出できる情報を重ねて質問しない。

| 分類 | Agentの扱い |
|---|---|
| Provided | 提供済み情報を根拠に利用 |
| Observed | 許可された既存コード・外部仕様等の確認情報を出典付きで利用 |
| Derived | 承認済み仕様から論理的に導出 |
| Delegated | 委譲された範囲で自律決定 |
| Proposed | 候補として提示。事実や確定事項として扱わない |
| Missing | 必要情報を要求 |
| Conflicting | 矛盾の解消を要求 |

例：承認済み請求書の編集禁止から編集拒否は導出可能。削除の可否はそれだけでは確定不能。外部情報の要求や設計選択肢の提案はできるが、回答・承認を偽造しない。

処理：既存の根拠を確認 → 委譲範囲を確認 → 許可された外部情報源で取得可能か確認 → 必要なら権限ある主体へExternal Input Requestを発行 → 回答後に依存する処理を再開。質問は集約し、独立した処理は継続する。未承認仕様を前提に本実装・提供しない。

### v0.3で示した構造例（正式Schemaではない）

```yaml
id: EIR-001
cluster: Behavior Engineering
required_information:
  question: 承認済み請求書の削除は可能か
  type: business_rule
  authority: product_owner
reason: 承認済み請求書の削除時の挙動を確定するため
affected_artifacts: [RULE-003, BEH-012]
options:
  - 削除を禁止する
  - 管理者のみ削除を許可する
  - 論理削除のみ許可する
blocking: true
status: unresolved
```

選択肢は仮の提案であり、完全な列挙や事実ではない。RequestとResponseの正式な分離はレビュー時点の提案。

### 依頼記録の単位（CP-03確定方針）

独立して回答・決定・承認などの結果を確定できるRequestは、発行時に**1依頼1ファイル**で正本化し、依頼と対応する回答・結果を同じ正本に記録する（D-17・D-21）。会話は継続でき、別個の結果が必要な依頼は元のRequestを参照する。回答・承認は明示された対象のRequestにだけ効き、LLMの事後解釈で分割・統合や他の依頼への効力の移転をしない。通常は各依頼へ直接回答でき、会話セッションを必須にしない（D-20）。

[意思決定台帳](decisions.md) ／ [記録・表示・応答の詳細](../design-details/review-details.md#cp-03の記録と回答)

## 承認・変更制御

Review Packageは差分、判断が必要な箇所、根拠、代替案、トレードオフ、未解決事項、自動検証結果を集約する。承認済み仕様・設計の変更はChange Requestとして適切な上位工程へ戻す。人間は必要に応じ内部にも介入可能。

| 変更 | 再承認の原案 |
|---|---|
| 業務ルール・機能仕様 | Gate 1と影響する後続承認 |
| モジュール境界・公開契約 | Gate 2と影響する後続承認 |
| 契約を維持した内部実装 | 原則Gate 3 |
| Refactoring・テスト追加 | 自動検証、提供承認は既存ポリシーに従う |

承認対象にIDとバージョンを付与し、依存元を記録する。[Gate 1](../architecture/overview.md#gate-1の承認と仕様成果物)の承認対象はC1・C2の対応する版の組（D-32）。Agentが承認済み成果物を暗黙に変更してはならない。実際の書き込み権限や承認の失効規則は未設計。

Traceabilityは多対多。Forward / Backward Traceability、Impact / Coverage / Consistency / Staleness Analysisで未実装、根拠のない実装、変更影響、未検証、矛盾、陳腐化を検出する構想。
