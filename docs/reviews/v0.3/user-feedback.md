# v0.3 ユーザーレビュー（発言の要旨）

この文書はユーザー自身の判断・要求を要約して保存する。回答側の設計提案は [proposals.md](proposals.md) に分離する。原文の逐語録ではない。

## 確認時の前提

現行設計を変更しないこと。確認事項はまず今の状態を把握するためのものであり、質問への回答やユーザーの肯定的評価をもって自動的にv0.4の仕様へ反映してはならない。

## 明示された方針・評価・要求

| ID | 対象 | ユーザーの認識・要求 |
|---|---|---|
| UF-01 | External Input Request | 構造化されたEIRに賛成。開発工程で発生する回答・承認事項を将来Webサービスで処理する構想。あらゆる承認事項を機械的に構造把握でき、ダッシュボードへ渡せる形式にする。外部入力は推測で補完しない原則は前ターンで必須採用を明示済み。 |
| UF-02 | データフロー | クラスタとプロセス双方を意識し、誰の出力が誰の入力につながるか図示する。 |
| UF-03 | Knowledge中心設計 | ResponsibilityからKnowledgeへ設計の中心を移すことを高く評価。凝集や変更単位を知識で考える。ユーザーが知識の境界へ介入し、それをもとにAgentが責務を決定する設計を期待。 |
| UF-04 | Knowledge Ownership | RDD Knowledge、DDD状態所有、Information Hiding Secretを統合した意図（誰が情報・知識を持つか）を理解。知識自体のresponsibilityを表現するという理解。一言で表現できればよいが、理念を理解した上では名称に納得。 |
| UF-05 | Project Management | Work UnitはProject Managementの領域。Task Breakdown、Work Package等の既存用語を使いたい。タスク並列性を重視。独立クラスタか、出力生成の補助としてユーザーから隠蔽するかは未決。意見を求める。 |
| UF-06 | Verification | Verification Obligationに検証手法が伴っていない。ハーネス化を重視し、自動検証できないものはVerificationと呼ばず仕様などに落とす。検証物は検証手法とその手法に使うものを成果物とする。言語による違いは差し替え可能な抽象概念として扱う。6.2で仕様を練るのか、検証物を作るのかを明確化してほしい。 |
| UF-07 | Implementation | C4に必須レビューゲートを設けない方針に賛成。TestやVerification Evidenceそのものがレビュー資産になるはず。人間の確認が必要な場合は前段階に問題があるのではないかという問題意識。 |
| UF-08 | Assurance | Agent主導で何をどう検証し何を出力するか。入出力と過程を自動化できるかを軸に再検討してほしい。 |
| UF-09 | 共通クラスタ契約 | 共通概念・インターフェースは今後の自動化・ハーネス化に有用と評価。 |
| UF-10 | Review Gate | ユーザーの判断内容と段階を制御し、高速かつ掌握された開発にするという認識が一致。 |
| UF-11 | 設計の順序 | Information Architecture等（v0.3の14章）は今回の対応が終わった後に改めて行う。 |

## 確認事項（変更指示ではない）

1. 各クラスタの統合前後で意味合い・粒度が大きく変わっていないか。表現したい内容を併記する。
2. Example MappingのQuestionをExternal Input Requestとした意図は何か。外部入力は重要なため厳密に詰める。
3. ADDのInterfaceとDbCのContractをPublic Contractとした理由。
4. ADDの設計判断、ADR、代替案をDesign Decisionとした理由。
5. Structural UnitでPackage / Module / Component等を統一する理由、メリット、トレードオフ。
6. XXX Verificationという名称を選んだ理由。

回答は [concept-audit.md](concept-audit.md) と [proposals.md](proposals.md) に保存した。コンテキスト残量への懸念から、採否レビューの途中で設計情報を外部化した。

## 引き継ぎ後の追加レビュー

旧回答の節番号は原文との照合ができない。以下は発言の要旨と、内容に基づく対応先。特に今回の6.2とUF-06の6.2は同一項目と仮定しない。判断の範囲は[意思決定台帳](../../governance/decisions.md)に記録する。

| ID | 旧節 | 発言の要旨 | 対応先 |
|---|---|---|---|
| UF-12 | 今回の対話 | 4概念の区別に賛成。いずれもExternal Inputの種類として扱う | REV-01〜03 |
| UF-13 | 2.2 | Acceptance CriterionとExternal Input Requestの「要注意」の理由を確認したい | C2、REV-02・16 |
| UF-14 | 3.2 | アプリケーション全体に関係する副作用を考慮しつつ、Interfaceが副作用に依存しすぎて境界が曖昧になることを懸念 | Public Contract、GAP-06、REV-16 |
| UF-15 | 5.1 | 分離自体に価値を感じないためKnowledge Ownershipを維持する | REV-04〜06 |
| UF-16 | 6.2 | 設計手法を単独で完成させた後でProject Managementに落とし込み、連携する方がよいかもしれない | REV-07〜08、順序の提案 |
| UF-17 | 7.4 | 要件から構築する点にPlatform Engineeringの側面がある | 文脈上はREV-09〜11と推定。「これら」の厳密な範囲は不明 |
| UF-18 | 8 | 考え方を支持。不足は工程を戻し適切なフローで補う | 文脈上はAssuranceと推定。REV-13〜15の詳細一括承認は含まない |

## 第1回 Control Plane（UF-19）

CP-01 B、CP-02 B、CP-04 Cを選択。判断と理由は[意思決定台帳 D-17〜19](../../governance/decisions.md)を参照。

CP-03は通常時にAIとのセッションを設けず、判断できる案件に次々回答する運用を希望（D-20）。A（1要求1回答）に自動化上の魅力を感じている。C（複数回答と解決結果の分離）も自動処理可能なら許容。意図が不明な場合の補足依頼とAgent側からの差し戻しを検討中。方式の選択は未確定。
