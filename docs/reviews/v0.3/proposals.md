# v0.3 — 次版への変更候補（未反映）

ここにある案は、レビューへの回答として提示した設計候補である。v0.3の正本ではない。ユーザーが明示した方針と詳細設計の採否を混同しない。採否は [変更候補台帳](change-register.md) で管理する。

## A. Control Planeとダッシュボード（REV-01〜03）

Execution Planeから構造化された要求をControl Planeへ提出し、API / EventでManagement Dashboardへ渡す。ユーザーの回答・承認をControl Planeで記録し、Agentの依存処理を再開する。

| 候補となるRequest | 要求する行為 |
|---|---|
| External Input Request | 事実・業務知識など外部情報の提供 |
| Decision Request | 選択肢からの意思決定 |
| Approval Request | 成果物・提案の承認 |
| Change Request | 承認済み事項の変更許可 |
| Evaluation Request | 人間・外部による評価 |

上位概念 `Human Interaction Request` は暫定案。Question / Information Gap / Request / Responseを区別する。内部調査・論理導出・委譲済み判断で解決できるQuestionはユーザーへ要求しない。情報の矛盾は根拠と権限者を示して解決する。質問の集約と、依存部分のみの停止を維持する。

ダッシュボードには未回答・承認待ち・変更要求・進捗・Evidenceを表示し、必要に応じ正本に遡れるようにする。構造化の例は以下。正式なJSON SchemaやAPIではない。

```yaml
schema_version: "1.0"
id: EIR-001
type: external_input_request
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

Request、Response、Authority、Resolution Recordを分離する。対象バージョンとdigestを固定し、変更後の内容に古い承認を適用しない。Decision Proposal / Alternative / Decision / Approval / Decision Recordも区別する。権限・認証・監査・再承認規則は未設計。

## B. Knowledge中心のStructural Engineering（REV-04〜06）

Knowledgeは判断・処理の根拠となる情報、Responsibilityはそれを使って果たすべき役割・保証。両者は同じではない。調整・通知のように独自のドメイン知識が少ない責務も存在する。Knowledge Ownershipは知識そのものと所有主体の関係を含むため、Knowledgeを独立要素としOwnershipを関係として表現する案。

```mermaid
flowchart TD
    S[Application Specification] --> K[Knowledge Discovery]
    K --> G[Knowledge Grouping]
    D[Change Driver] --> G
    G --> B[Knowledge Boundary]
    B --> R[Responsibility Derivation / Allocation]
    S -->|Behavior| R
    R --> U[Structural Unit]
    U --> P[Public Contract]
    P --> E[Structural Evaluation]
    E -. refinement .-> G
```

ユーザーが介入するのはKnowledge Boundary（どの知識を同じ境界で所有・隠蔽するか）、Agentが最適化するのは必要な責務と具体的構造・公開契約。介入点を新しい常時必須ゲートにするかは未決。知識境界は物理モジュールと必ずしも1対1ではない。一つのモジュールが複数の知識境界を含んでもよい。Behaviorを責務導出の入力に残して責務欠落を防ぐ。

例：文書形式・項目抽出、妥当性・重複判定、承認規則・承認状態、永続化方式を知識境界の候補にする。CSVとExcelを別モジュールにする必然性はなく、変更理由・公開契約・品質を評価する。設計評価は比較であり、変更局所性の実証ではない。

## C. Project Management / Orchestration（REV-07〜08）

既存PM用語を使用する方針。WBSは成果物中心の作業範囲の階層分解、Work Packageは管理可能な作業範囲、Activity / Taskは実行作業、Milestoneは到達点、Activity Networkは実行依存、Critical Pathは完了時期を制約する経路。WBSとTask Dependency Graphは別。前者は成果物網羅性、後者は実行順序・並列性の制御に使う。

| 配置案 | 長所 | 短所 |
|---|---|---|
| C4内部 | 公開インターフェースが増えない | 他クラスタに再利用しづらい |
| 独立した直列クラスタ | 責務・入出力が明確 | 工程が増え、補助活動が外部に露出する |
| 横断Orchestration Plane（回答側の推奨） | 仕様化・設計も含めた依存管理、スケジューリング、並列実行 | 制御機構が複雑化する |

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

C4は仕様・設計に適合する実装を作る。C5は特定の最終成果物を提供できるだけの証跡が揃っているか評価する。新しい検証手法を無条件に再定義・再実行するのではなく、Evidenceの再利用・不足分の実行・外部評価を統合する案。

| Process（候補） | Input | Output | 自動化の可否 |
|---|---|---|---|
| Release Candidate Preparation | Source Code、Build Definition | Release Candidate | 可能 |
| Evidence Assessment | Candidate、Evidence、Policy | Evidence Coverage、Evidence Gap | 可能 |
| Verification Orchestration | Evidence Gap、Verification Assets | 追加Evidence | 可能 |
| External Evaluation | 評価基準、Candidate | Evaluation Request / Record | 人間・外部依存 |
| Readiness Assessment | Evidence、Evaluation Record、Policy | Readiness Report | 構造化基準があれば可能 |
| Release Authorization | Readiness Report | Approval Record | 人間または事前承認ポリシー（未決） |
| Delivery | Approved Release Candidate、環境・権限 | Application、Delivery Record | 条件付きで可能 |

Evidence AssessmentはCoverage（必要条件への対応）、Freshness、Integrity、Applicability、Conformance、Completenessを評価する。C4のEvidenceが同じ成果物・適切な環境に対し有効なら再利用できる。必要な検証の追加・再実行が不足する場合はC4や共通実行機構へ接続する設計が必要。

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
