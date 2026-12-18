# v0.3 — 次版への変更候補（未反映）

[追加レビュー UF-12〜23](user-feedback.md)を踏まえた変更候補。採否は[変更候補台帳](change-register.md)、確定した方針は[意思決定台帳](../../governance/decisions.md)を参照。明示的に確定した方針以外の具体的な手順・型・例は未承認。v0.3のベースラインと[現状図](dataflow.html)は維持する。

## A. Control Planeとダッシュボード（REV-01〜03）

External Inputの種類（D-14）、永続管理の範囲（D-17）、Requestで相手に求める行為（D-18）を区別する。通常は直接回答でき、個別決定と成果物の承認を区別する（D-19〜20）。CP-03では会話を継続しつつ、独立して回答を確定できる依頼を発行した時点で1依頼1ファイルに分ける[設計方針](../../governance/control-plane.md#依頼記録の単位cp-03確定方針)が確定した（D-21）。正式Schema、回答や差し戻しの詳細は未決。

| External Inputの種類 | 表すもの | 請求書の例 |
|---|---|---|
| Question | 解決したい疑問 | 承認済みでも削除できるか |
| Information Gap | 根拠を確認した結果、足りない情報や判断 | 編集禁止の規則だけでは削除可否が決まらない |
| Request | 権限者に具体的に求める行為 | 現行規則の提示、規則がなければ方針の決定 |
| Response | 要求に対する回答 | 「現行規則に記載なし」という回答では方針決定が残る |

**2.2の要注意点（UF-13）**。C2の統合表でQuestionをそのままExternal Input Requestに置換すると、既存の根拠で解ける疑問まで外部送信される。分類と送信は別の判断になる。C2のConsistency Analysisで根拠・委譲範囲を確認し、外部対応が必要な不足だけをControl Planeへ渡す。同じ不足に関する複数の疑問はまとめられる。回答後は不足ごとに解消を確認し、対応する処理だけを再開する。定例の承認要求は疑問の発生を条件としない。

Execution Planeから構造化された要求をControl Planeへ提出し、API / EventでManagement Dashboardへ渡す。ユーザーの回答・承認をControl Planeで記録する。該当処理の再開は[不足の解消確認と再開](../../governance/control-plane.md#不足の解消確認と再開)の条件に従う（D-35）。

| 共通Requestの分類（D-18） | 要求する行為 |
|---|---|
| Information Request | 事実・業務知識など外部情報の提供 |
| Decision Request | 選択肢からの意思決定 |
| Approval Request | 成果物・提案の承認 |
| Change Request | 承認済み事項の変更許可 |
| Evaluation Request | 人間・外部による評価 |

上位概念 `Human Interaction Request` は暫定案。Question / Information Gap / Request / Responseを区別する。内部調査・論理導出・委譲済み判断で解決できるQuestionはユーザーへ要求しない。情報の矛盾は根拠と権限者を示して解決する。質問の集約と、依存部分のみの停止を維持する。

ダッシュボードには未回答・承認待ち・変更要求・進捗・Evidenceを表示し、必要に応じ正本に遡れるようにする。構造化の例は以下。正式なJSON SchemaやAPIではない。

```yaml
schema_version: "1.0"
id: EIR-001
  type: information_request
status: pending
origin:
  cluster: behavior_engineering
  process: semantic_discovery
authority:
  role: domain_expert
question:
  title: 承認済み請求書の削除可否
  description: 削除可能かを回答してください
response_schema:
  type: string
  enum: [prohibited, administrator_only, logical_deletion_only]
affected_artifacts: [RULE-003, BEH-012]
blocked_processes: [behavior_derivation]
resolution:
  required: true
  allow_agent_resolution: false
```

```yaml
schema_version: "1.0"
id: APR-001
type: approval_request
status: pending
origin:
  cluster: structural_engineering
  gate: design
subject:
  artifact_id: DESIGN-001
  version: "1.2.0"
  digest: "<content-hash>"
decisions: [DD-001, DD-002]
review_package:
  summary_ref: REVIEW-001
  diff_ref: DIFF-001
allowed_responses: [approve, reject, request_revision]
authority:
  role: project_owner
```

Request、Response、Authority、Resolution Recordは概念上区別する案。別個の正本ファイルを意味せず、依頼と対応する回答・結果はD-21に従って同じファイルに保持する。対象バージョンとdigestを固定し、変更後の内容に古い承認を適用しない。Decision Proposal / Alternative / Decision / Approval / Decision Recordも区別する。権限・認証・監査・再承認規則は未設計。

## C2からC3・C4へ渡すAcceptance Criterion（UF-13、REV-16）

以下はレビュー時の提案。採用済みの範囲は[C2の確定方針](../../clusters/02-behavior.md#interactionと受け入れ条件)を参照（D-29・D-30）。

**2.2の要注意点**。Behavior Exampleの期待結果は特定の前提・操作で観測する結果。Acceptance Criterionは対象範囲を受け入れるための条件。両者を同一視すると、例に登場した一点だけで全範囲を受け入れたり、逆に一例から未決定の一般則を作ったりする。

例として「承認済み請求書の編集を拒否し、内容を保持する」というRuleがあるとする。金額変更を拒否した例だけでは、明細変更時の保持も、拒否された金額が実際に保存されていないことも確認できない。

提案ではC2のAcceptance DefinitionがCapabilityの範囲、Rule、Invariant、Quality Requirementを参照し、Behavior Exampleと照合する。拒否と内容保持を別々に追跡できるようにし、複数の例から同じ条件を参照できるようにする。例のない条件は欠落候補として残す。Gate 1で範囲を確認し、C4は自動判定可能な条件の検証を構築する。受け入れ条件の存在だけで合格とはしない。

## B. Knowledge中心のStructural Engineering（REV-04〜06・16）

この節の図は検討時の案。採用した工程順序、境界承認、C4への引き渡しは[C3の確定方針](../../clusters/03-structural.md#c3レビュー後の確定方針)が正本（D-22・D-23）。

D-15に従い、Knowledge Ownershipの中で「何を、どこで所有・管理・隠蔽するか」を扱う。所有先が未決の段階では候補として比較する。Responsibilityは果たすべき役割・保証であり、調整・通知などもBehaviorから導出する。

```mermaid
flowchart TD
    S[Application Specification] --> K[Knowledge Ownership 候補]
    D[Change Driver / Design Context] --> K
    K --> B[知識境界の比較・ユーザー介入]
    S -->|Behavior / Rule / Invariant| R[Responsibility Derivation]
    B --> M[責務配置と協調関係の分析]
    R --> M
    M --> U[Structural Unit]
    M -->|Collaboration| P
    U --> P[Public Contract]
    P -. 境界の再検討 .-> M
    P --> E[Structural Evaluation]
    E -. 知識の漏洩や変更の波及 .-> K
```

ユーザーが介入するのはKnowledge Boundary（どの知識を同じ境界で所有・隠蔽するか）、Agentが最適化するのは必要な責務と具体的構造・公開契約。初回と承認済み境界の変更時に工程中の個別承認を行い、Gate 2は全体の承認に維持する（D-23）。知識境界は物理モジュールと必ずしも1対1ではない。一つのモジュールが複数の知識境界を含んでもよい。Behaviorを責務導出の入力に残して責務欠落を防ぐ。

例：文書形式・項目抽出、妥当性・重複判定、承認規則・承認状態、永続化方式を知識境界の候補にする。CSVとExcelを別モジュールにする必然性はなく、変更理由・公開契約・品質を評価する。設計評価は比較であり、変更局所性の実証ではない。

### 3.2 副作用をどこまで公開するか（UF-14、GAP-04〜06）

提案では、責務を割り当てた後にScenarioをたどり、境界を越える依頼と必要な保証をCollaborationとして抽出する。Contract Designはそれを入力に、Interfaceで操作・入出力を、Contractで利用側が依存してよい結果と失敗時の保証を示す。

例えば請求書の承認後に通知が必要でも、承認の戻り値に通知先や再送回数まで載せると通知方式の変更が呼び出し側へ波及する。受け入れ条件が「通知依頼の受付まで」ならその保証を明記し、キューや再送方式は隠す。「相手への到達まで」なら受付だけで成功にできない。完了を観測する方法を協調先と再検討する。保証水準が仕様にない場合はC2に戻す。内部方式の変更で利用側の修正が必要になる場合は境界を再評価する。

## C. Project Management / Orchestration（REV-07〜08）

本体では成果物と承認の依存を明示する。PM／Orchestrationの導入は本体完成後の接続工程とし、以下は将来の接続・配置の検討案とする。

UF-16を受け、先に各クラスタの成果物、依存、変更可能範囲、完了条件をPMツールに依存せず定義する案を推奨する。手法が単独で成立してから、成果物の範囲をWork Packageへ、実行活動をTaskへ、前提関係を依存グラフへ対応付ける。並列実行の安全性は引き続き検討対象とし、配置は保留する。後から対応付けにくい依存を見落とすリスクがあるため、設計中も共有資源と書き込み範囲は点検する。

既存PM用語を使用する方針。WBSは成果物中心の作業範囲の階層分解、Work Packageは管理可能な作業範囲、Activity / Taskは実行作業、Milestoneは到達点、Activity Networkは実行依存、Critical Pathは完了時期を制約する経路。WBSとTask Dependency Graphは別。前者は成果物網羅性、後者は実行順序・並列性の制御に使う。

| 配置案 | 長所 | 短所 |
|---|---|---|
| C4内部 | 公開インターフェースが増えない | 他クラスタに再利用しづらい |
| 独立した直列クラスタ | 責務・入出力が明確 | 工程が増え、補助活動が外部に露出する |
| 横断Orchestration Plane | 仕様化・設計も含めた依存管理、スケジューリング、並列実行 | 制御機構が複雑化する |

Control Planeは許可・承認、Orchestration Planeは何を誰にどの順で実行させるか。ユーザーが通常Task一つずつを承認する必要はない。並列化は依存がないだけで成立しない。確定入力・固定契約、依存解消、書き込み範囲の競合なし、共有リソースの競合なし、独立した完了判定、統合時の検証が必要。

```yaml
id: TASK-001
work_package: WP-001
objective:
  artifact: MOD-001
  responsibility: RESP-003
inputs: [CONTRACT-001, RULE-002, BEH-003]
deliverables: [src/extraction/, tests/extraction/]
depends_on: [TASK-000]
workspace:
  write_scope: ['src/extraction/**', 'tests/extraction/**']
constraints:
  - 公開契約を変更しない
  - 他モジュールの内部実装を参照しない
completion:
  verification_refs: [VER-001, VER-002]
```

配置、実行単位、変更単位、状態遷移、競合制御、再計画、リソース制限は未確定。良いモジュール境界は並列実装を助けるが、並列可能性を保証するものではない。

## D. 実行可能なVerification（REV-09〜12）

採用された責務と証跡の契約は[C4の確定方針](../../clusters/04-implementation.md#c4レビュー後の確定方針)を参照。以下は詳細検討の出発点であり、実行順・正式Schema・失効ルール・公開条件を確定しない。

### 要件から検証環境を導く案（UF-17、旧7.4の対応先は推定）

例えば応答時間の要件があれば、C2で対象操作、負荷条件、測定区間、判定指標と閾値を明確にする。C3で必要な観測点と環境制約を設計し、C4で負荷生成、データ準備、計測、機械判定、証跡保存を実行可能にする。閾値が欠けていればC2へ戻し、実測値を基に合格条件を決めない。

複数の検証で共用する環境構築・実行・証跡収集の能力を要件から導く部分にPlatform Engineeringの観点を取り入れる。案件固有の合格条件は上位仕様を参照する。共用化の利点は再現性であり、先に共通基盤を固定すると個別の環境条件を表現しにくくなる。独立基盤の採用や実装は保留する。

ユーザーの方針：自動検証できないものをVerificationと呼ばず、仕様などに保持する。Verificationは検証手法とそれに使用する実行可能物を成果物とする。言語・ツールに依存する部分を交換可能にする。C4に通常時の必須人間レビューを設けない。

| 概念 | 役割 |
|---|---|
| Specification / Acceptance Criterion | 守るべき仕様・合格条件 |
| Verification Requirement（候補名） | 上位仕様のうち示すべき条件。まだVerificationではない |
| Verification Method | 検証手法（例：Property-Based Testing、Dependency Analysis） |
| Executable Artifact | テストコード、解析ルール、実行スクリプト等 |
| Oracle | 観測結果の機械的な合否判定基準 |
| Verification Adapter | 抽象手法を言語・ツール固有の実行へ接続 |
| Verification Definition | 対象、根拠仕様、Method、Artifact、環境、Oracle、Evidence Schemaの集約 |
| Verification Execution | 実行活動 |
| Verification Evidence | 実行対象・実行結果・証跡 |

C4のVerification Designは仕様を再定義しない。Target Identification → Method Selection → Oracle Binding → Artifact Generation → Executability Check → Verification Registrationにより、承認済み仕様から実行可能な検証を構築する。Oracleを実装結果から逆算しない。仕様の合格条件を勝手に弱めない。自動化できない条件は仕様側に保持し、必要に応じ外部評価要求へ。検証手段が未確定なものは合格扱いしない。

Methodの例：Example-Based Testing（pytest/Vitest/JUnit）、PBT（Hypothesis/fast-check）、Contract Testing（Pact/Schema Validator）、Dependency Analysis（ArchUnit/Import Linter）、Type Checking、Performance Testing、Security Analysis、Mutation Testing、Formal Verification。Adapter差し替えは検証強度・判定意味の同等性を確認する。

```yaml
id: VER-001
target:
  type: behavior
  refs: [BEH-012, RULE-003]
method:
  type: example_based_testing
adapter:
  id: pytest
artifacts:
  - path: tests/invoice/test_approved_invoice.py
    type: executable_test
execution:
  environment: test
  entrypoint:
    command: pytest
    args: [tests/invoice/test_approved_invoice.py]
oracle:
  type: test_runner_result
  expected: {failed: 0, errors: 0, skipped: 0}
evidence:
  format: junit_xml
  path: reports/VER-001.xml
```

このOracle例はテストランナー結果の集約例にすぎず、個別の期待値は実行可能テストに根拠付きで定義する必要がある。空のテスト集合を合格としない規則などは次版で詰める。

```yaml
id: EVIDENCE-001
verification_id: VER-001
subject:
  artifact_id: BUILD-001
  digest: "<build-hash>"
  source_revision: "<commit-hash>"
verification_revision:
  digest: "<verification-hash>"
execution:
  environment: test
  adapter: pytest
result:
  status: passed
  executed: 5
  passed: 5
  failed: 0
  skipped: 0
attachments: [reports/VER-001.xml]
```

Status例：passed / failed / error / blocked / not_run / stale。後4種をpassed扱いしない。対象や検証物の変更はEvidenceの適用可能性を評価する。環境差・再現性・出所・期限も考慮が必要。

C4はTest、Verification Definition、Evidence、Traceability、Design Conformanceをレビュー資産として出力する。通常の人間レビューは不要。外部API変更や実装時にしか判明しない実現可能性の問題は起こり得るので、すべて上流設計の過失とは限らない。EIR / Change Requestで正しい上位境界へ戻す。

## E. Assuranceの再構成（REV-13〜15）

採用された責務とGate 3への成果物契約は[C5の確定方針](../../clusters/05-assurance.md#c5レビュー後の確定方針)を参照。以下は工程設計の参考案で、Release Policyや公開条件・詳細な評価規則は未確定。

C4は仕様・設計に適合する実装を作る。C5は特定の最終成果物を提供できるだけの証跡が揃っているか評価する。新しい検証手法を無条件に再定義・再実行するのではなく、Evidenceの再利用・不足分の実行・外部評価を統合する案。

| Process（候補） | Input | Output | 自動化の可否 |
|---|---|---|---|
| Release Candidate Preparation | C4のApplication Candidate、配布条件 | Release Candidate、元のCandidateとの対応 | 可能 |
| Evidence Assessment | Release Candidate、C4のEvidence、承認済み仕様・設計、Policy | Evidence Coverage、Evidence Gap | 基準が明確なら可能 |
| 不足の差し戻しと再評価 | Evidence Gap、根拠仕様、対象版 | 該当工程への依頼、補完後の再評価結果 | 差し戻し先と条件が明確なら可能 |
| External Evaluation | 評価基準、Candidate | Evaluation Request / Record | 人間・外部依存 |
| Readiness Assessment | Release Candidate、運用環境、Evidence、Coverage、Gap、Evaluation Record、Policy | Operational Evidence、Assurance Report | 構造化基準があれば可能 |
| Release Authorization | Release Candidate、Assurance Report | Approval Record | Gate 3で人間が判断。事前承認ポリシーは未決 |
| Delivery | Approved Release Candidate、環境・権限 | Application、Delivery Record | 条件付きで可能 |

### 不足を生成元へ戻す案（D-16、UF-18、GAP-08〜13）

C4で最終変更後のSource CodeとBuild DefinitionからApplication Candidateを生成する案。C5は配布準備後のRelease Candidateと版・環境・検証物・対象範囲を照合し、有効なEvidenceを再利用する。再包装などで対象が変わった場合は影響を確認し、適用根拠のない結果を流用しない。

| C5で見つかった不足・不適合 | 戻す先 | 再評価に必要な出力 |
|---|---|---|
| 目的・成功条件、業務ルール・受け入れ条件が曖昧 | C1またはC2、必要に応じ外部へ照会 | 明確化した仕様。承認済み内容の変更はGate 1へ |
| 知識境界や公開保証が不足 | C3 | 修正した設計。承認済み境界・契約の変更はGate 2へ |
| 手法・実行物・判定基準の実装が不足 | C4 Verification Design | 根拠付きの検証資産と実行結果 |
| 実行漏れ・旧版の証跡・実装不適合 | C4 Verification Execution、実装不適合ならImplementationから | 修正時は再ビルドし、該当版のEvidenceを再提出 |
| 配布設定・運用確認が不足 | C5 Release Preparation / Readiness Assessment | 配布候補と運用証跡 |
| 実利用者の評価が必要 | Control Plane経由で評価主体へ | 評価記録。未取得なら未評価と明示 |

差し戻し時は不足の根拠・対象版・再開条件を示し、独立作業は継続する。再提出後は影響を受けた下流成果物と承認を再評価する。同じ不足で進展がなければ未解決の依存を示す。C5のReadiness Assessmentで証跡への参照、外部評価、既知の制限、未検証事項をAssurance Reportに集約し、Release CandidateとともにGate 3へ渡す案。

| 評価対象 | 検証手段と出力 | 自動化 |
|---|---|---|
| 要求の網羅性 | Traceability解析 → Coverage Report | 可能。ただし意味上の網羅性の証明ではない |
| 挙動・契約・構造・不変条件 | 既存Verification Assets → 対応Evidence | 可能 |
| 統合動作 | E2E / Integration Assets → System Evidence | 可能 |
| 性能 | Benchmark、閾値 → Performance Evidence | 条件付き |
| セキュリティ | 静的解析・依存・設定検査等 → Security Evidence | 部分的。未知の脆弱性不存在は保証しない |
| ビルド・配布 | 再ビルド・パッケージ検査 → Build / Release Evidence | 条件付き |
| 運用 | Smoke Test、復旧試験 → Operational Evidence | 環境・権限次第 |
| 操作性 | 操作試験、利用者評価 → Evaluation Record | 部分的 |
| 目的達成 | KPI測定、利用結果、外部評価 → Validation Record | 実利用等に依存 |

機械的に観測・合否判定できるものだけをVerificationとする。人間や外部評価が必要なものはEvaluation Request / Recordとして分離し、Agentの主観を合格にしない。実際の利用前に測れない目標は未検証として残す。

```yaml
id: RELEASE-POLICY-001
required:
  behavior_verification: {coverage: 1.0, status: passed}
  contract_verification: {status: passed}
  structural_verification: {status: passed}
  system_verification: {status: passed}
  security: {unresolved_critical_findings: 0}
  build: {status: passed}
  external_input: {unresolved_blocking_requests: 0}
approval:
  required: true
  authority: project_owner
```

数値・要求は例示であり、正式なRelease Policyはプロジェクトの目的・制約・リスクを根拠に定義する。coverage 100%は登録済み検証義務に対する対応率であり、完全な無欠陥を意味しない。

```yaml
id: EVAL-001
type: evaluation_request
target:
  artifact: APPLICATION-CANDIDATE-001
criteria:
  - 利用者が請求書登録を迷わず完了できる
procedure: [請求書を取り込む, 抽出結果を確認する, 登録を完了する]
response_schema:
  type: object
  properties:
    accepted: {type: boolean}
    feedback: {type: string}
authority:
  role: product_owner
```

最終Release Package案：Application Artifact、Verification Evidence、Evidence Coverage、Evaluation Records、Known Limitations、Unverified Requirements、Release Readiness、Approval Records、Deployment Information。Gate 3には判断に必要な差分・例外・未検証・証跡への参照を集約する。詳細は必要時に閲覧する。

## F. 横断機構（配置案）

```text
Agent-First Development Architecture
├── Control Plane                # 意思決定、外部情報、承認、変更制御
├── Orchestration Plane          # 提案：WBS / Task / 依存 / 並列実行
├── Verification Infrastructure  # 提案：Definition / Method / Adapter / Artifact / Evidence
└── Execution Plane              # 既存の5クラスタ
```

Verification InfrastructureはC4/C5だけでなく、要求の参照整合性、構造設計の循環依存など、機械的に検査できる上位成果物にも利用する考え。配置の採否は未確定。Information Architecture、正式Schema、Derivation Rules等は今回のレビュー対応後に進める。
