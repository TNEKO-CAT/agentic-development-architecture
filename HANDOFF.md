# Codexへの引き継ぎ

## 1. 現在地

**v0.4の概念設計は承認済み。** 対象は `bd98335588ef12d28719c44f344186ac004653fa` の設計本体と[工程間の通し確認](docs/reviews/v0.3/integration-check.md)。承認後もPM／Orchestrationの接続、リリース条件、正式Schema・手順は[後続の詳細設計](#4-後続の詳細設計)として扱う。アプリケーション、ハーネス、ダッシュボードの実装や製品提供はこの承認に含まない。

ゴールは、Problem / Desire（課題・欲求）をApplication（利用可能なアプリケーション）へ変換するAgent-First開発体系。人間が決定すべきものだけをレビューし、Agentに内部の具体化・設計・実装・検証を委譲する。Information HidingとDeep Modulesをソフトウェア構造と開発プロセス自身に適用する。

## 2. 読む順序

| 優先 | ファイル | 目的 |
|---|---|---|
| 1 | [意思決定台帳](docs/governance/decisions.md) | ユーザーの明示方針と作業ベースラインの区別 |
| 2 | [現行アーキテクチャ v0.4](docs/architecture/overview.md) | 承認済みの5クラスタ、3ゲート、Control Plane、工程間の入出力 |
| 3 | [最新ユーザーレビュー](docs/reviews/v0.3/user-feedback.md) | 設計思想・要求・確認事項 |
| 4 | [変更候補台帳](docs/reviews/v0.3/change-register.md) | REV-01〜16の採否・状態 |
| 5 | [既知の欠落](docs/reviews/v0.3/known-gaps.md) | GAP-01〜13の対応状況と保留事項 |
| 6 | [対応案](docs/reviews/v0.3/proposals.md) | 詳細な変更候補と根拠 |
| 7 | [意味・粒度の監査](docs/reviews/v0.3/concept-audit.md) | 統合概念の妥当性・トレードオフ |
| 8 | [現行の通し図と入出力](docs/architecture/overview.md#工程間の入出力) ／ [v0.3原案図](docs/reviews/v0.3/dataflow.html) | 現行の工程間接続と、比較用の原案 |

[工程間の通し確認](docs/reviews/v0.3/integration-check.md)に、正常経路と差し戻し経路の照合結果を残す。

各クラスタの詳細は `docs/clusters/`、初期思想と歴史は `docs/history/`。必要な範囲だけ読み、過去の全コンテキストを毎回読み込まなくてよい。

## 3. v0.4で確定した設計と保留事項

追加レビューは[UF-12〜29](docs/reviews/v0.3/user-feedback.md)、判断は[D-14〜35](docs/governance/decisions.md)、改訂候補は[proposals.md](docs/reviews/v0.3/proposals.md)を参照。旧節番号の対応は内容から復元した。第1回のCP-03は依頼記録の単位と効力の範囲を確定した（D-21、UF-20）。C1〜C3合同レビューで境界、責務配置、越境協調、工程内の承認を確定した（D-22・D-23、UF-21）。C4の検証の分担、候補生成、証跡再利用を確定した（D-24・D-25、UF-22）。C5の証跡適用・提供固有の確認、Gate 3への引き渡しを確定した（D-26・D-27、UF-23）。手順・事例・保留案は[設計レビューの詳細](docs/design-details/review-details.md)を参照。PM／Orchestrationの導入は、設計本体の完成後に接続する別工程として扱う。配置や運用方法は未決。

| 議題 | 確定した内容と保留事項 | 関連 |
|---|---|---|
| Control Plane | [変更候補の着手・再承認を振り分ける方針](docs/governance/control-plane.md#変更候補と再承認の振り分け)は確定。[不足の解消確認と再開](docs/governance/control-plane.md#不足の解消確認と再開)はD-35で確定。正式Schema、詳細な判定手順・状態遷移、ダッシュボードとの責務境界は別途 | REV-01〜03、D-06・07・14・17〜21・33〜35 |
| Structural Engineering | [知識境界・責務配置と工程内承認](docs/clusters/03-structural.md#c3レビュー後の確定方針)は設計反映済み。Structural Unitの種別保持や正式Schemaは別途検討 | REV-04〜06、D-15・22・23、GAP-04〜06 |
| Project Management / Orchestration | 本体には追加しない。成果物・承認・依存を本体で明示し、WBSやTask、配置、安全な並列実行は後続の接続工程で扱う | REV-07〜08、GAP-07 |
| Verification | [検証の分担・候補・証跡の契約](docs/clusters/04-implementation.md#c4レビュー後の確定方針)を反映済み。実行手順・詳細Schema・細かな失効は別途 | REV-09〜12、GAP-08〜10 |
| Assurance | [証跡適用とGate 3の成果物契約](docs/clusters/05-assurance.md#c5レビュー後の確定方針)は確定。Release Policy、全件チェックと公開条件は保留 | REV-13〜15、D-16・26・27、GAP-10〜13 |
| 統合概念と残存GAP | [Actorの配置](docs/clusters/02-behavior.md#actorの配置)と[Interaction・受け入れ条件の正本](docs/clusters/02-behavior.md#interactionと受け入れ条件)はC2で確定。[Riskの分担と受け渡し](docs/clusters/01-intent.md#riskの担当と受け渡し)はC1に反映（D-31） | REV-16、GAP-01〜03、concept-audit |
| Gate 1 | [C1・C2の別正本の対応版を一度に承認](docs/architecture/overview.md#gate-1の承認と仕様成果物)で確定。再承認と再開の原則はD-34・D-35。具体的な判定手順は別途 | D-32、UF-27 |
| 統合チェック | [正常経路と差し戻し経路の通し確認](docs/reviews/v0.3/integration-check.md)を完了し、既決の成果物・版・責任・承認のつながりを確認した | 全REV/GAP |

特にKnowledge中心設計ではユーザー介入を追加することと、必須確認回数を増やさないことの両立を検討する。並列性の議題ではWBSの網羅性と依存グラフの実行可能性を混同しない。Verificationの名称はユーザーの機械実行可能性の定義を守る。Agentの主観評価をEvidenceに置き換えない。

## 4. 後続の詳細設計

この順序の大枠はユーザーが「今回の対応の後で」と指定したもの。具体的な順序は暫定。

| 領域 | 定義するもの |
|---|---|
| Information Architecture | 情報要素の型・属性・関係・多重度、正本、導出と参照の区別 |
| Artifact Schema | クラスタの正式な入出力、機械判読可能なSchema、版管理 |
| Derivation / External Input Rules | 論理導出可能性、委譲判断、根拠、外部要求の条件 |
| Entry / Exit / Evaluation Rules | 開始・完了条件、整合性チェック、自動判定 |
| Authority Model / Control Plane | 権限、承認、回答、再承認、変更伝播、監査、実効的な書き込み制御 |
| Orchestration | 作業管理・並列実行・競合・再計画・Agent割当 |
| Verification Infrastructure | 実行契約、Adapter、Evidenceの有効性・完全性・再現性 |
| Agent Protocol / Harness | クラスタ共通の状態遷移、例外、実行・検証の自動化 |
| Workflow Scope / Tailoring | プロジェクト・機能・変更単位、規模に応じた工程の統合・省略 |
| Dashboard | 外部入力、判断、承認、進捗、証跡を構造化して処理するWebサービス |

## 5. 進め方

1. 選択した議題の現行設計、ユーザー要求、対応案、未決事項を確認する。
2. 代替案を入出力・レビュー負担・変更局所性・自動化・並列性の観点で比較する。外部からしか確定できない情報は要求する。
3. ユーザーの確認が必要な判断をまとめ、承認前に確定仕様へ反映しない。ユーザーが委譲した判断は根拠付きで進める。
4. 採否が決まれば対応するREV/GAPと関連クラスタ文書・データフローを更新する。未解決の接続は明記し、暗黙に補完しない。
5. 変更単位でGitコミットを作り、変更理由・判断主体・関連IDを記録する。設計提案のコミットを承認記録と同一視しない。設計版の承認、タグ作成、製品公開は別の行為として扱う。

## 6. 最初にCodexへ渡す指示の例

```text
このリポジトリのAGENTS.mdとHANDOFF.mdを読み、承認済みのv0.4概念設計を引き継いでください。
現行設計、比較用のv0.3原案、未承認の提案、GAPを区別してください。
まず依頼された作業に関係する確定方針と保留事項を確認してください。
未承認の変更はv0.4の正本に反映せず、提案として分離してください。
必要な外部情報や私の意思決定が不足する場合は、根拠・影響・選択肢を添えて構造化して要求してください。
決定後は関連文書を更新し、判断理由をGitコミットに残してください。
この時点ではダッシュボードやハーネスの実装には着手しないでください。
```

## 7. この引き継ぎの制約

会話の逐語録ではなく設計上の要点と判断経緯を記録した。v0.1〜v0.3のGit履歴は過去の会話から再構成したもので、当時作られたコミットではない。v0.3原案の図は比較用のHTMLとして保存した。過去の文献参照は設計の出典として記録しているが、新規の外部検証はしていない。
