# Agent-First Development Architecture

人間が仕様・設計の意思決定権を保持し、Agentが分析・設計・実装・検証を主体的に担う開発方法論の設計リポジトリ。

このリポジトリは設計対話をもとに再構成したもので、実装済みのフレームワークではない。既存手法を統合し、少ない確認で開発速度と掌握性を両立することを目指す。

- [設計の出発点](docs/history/origin.md)

- [v0.1 直列ワークフロー](docs/history/v0.1.md)
- [v0.2 クラスタリング](docs/history/v0.2.md)
- [現行アーキテクチャ](docs/architecture/overview.md)（v0.3ベースラインと採択済み方針）
- [Control Plane](docs/governance/control-plane.md)
- [最新ユーザーレビュー](docs/reviews/v0.3/user-feedback.md)
- [現行の通し図と入出力](docs/architecture/overview.md#工程間の入出力) ／ [v0.3原案図](docs/reviews/v0.3/dataflow.html)
- [統合概念の監査](docs/reviews/v0.3/concept-audit.md)
- [既知の欠落 GAP-01〜13](docs/reviews/v0.3/known-gaps.md)
- [次版への変更候補 REV-01〜16](docs/reviews/v0.3/change-register.md)

## 現在地と再開方法

**現行ベースライン：v0.3。レビュー記録まで保存済み。v0.4は未確定。**

最初に [HANDOFF.md](HANDOFF.md)、[AGENTS.md](AGENTS.md)、[意思決定台帳](docs/governance/decisions.md) を読む。具体的な次版への対応案は [proposals.md](docs/reviews/v0.3/proposals.md) にある。

## Git履歴

| タグ／時点 | コミットメッセージ | 収録内容 |
|---|---|---|
| 初期 | `docs: 設計の起点と採用・不採用の思想を記録する` | BDD・DDD・TDDからの検討、Information Hiding / Deep Modules、MDD不採用 |
| `v0.1` | `docs(v0.1): 欲求から提供までの11工程とレビュー境界を定義する` | 各工程の入出力、レビュー観点、補完手法 |
| `v0.2` | `docs(v0.2): 5クラスタと3レビューゲートへ集約する` | クラスタリング、Deep Workflow、外部入力 |
| `v0.3` | `docs(v0.3): 開発手法の要素を統合し5クラスタとControl Planeを定義する` | 29プロセス、統合要素、外部入力、共通契約 |
| `v0.3-review` | `docs(review): v0.3を維持しユーザーレビューと13の欠落・16の変更候補を保存する` | レビュー、図、意味監査、GAP、REV、提案 |
| 引き継ぎ | `docs(handoff): 意思決定台帳とCodex向け保守手順を追加する` | AGENTS、HANDOFF、次に決める事項 |

```bash
git log --oneline --decorate
git show v0.1:docs/history/v0.1.md
git show v0.2:docs/history/v0.2.md
git show v0.3:docs/architecture/overview.md
git diff v0.3 v0.3-review --stat
```

各版は実際のGitコミット・タグとして保存しているが、過去の会話から復元した履歴であり当時作られたコミットではない。詳細な承認状態は台帳を参照すること。

## 構成

```text
AGENTS.md                    Agent向け指示
HANDOFF.md                   再開手順、次に決めること
README.md                    入口、バージョン履歴
docs/
  history/                   出発点、v0.1、v0.2
  architecture/overview.md   v0.3全体設計
  clusters/                  各クラスタの入出力・要素・プロセス
  governance/                Control Plane、意思決定台帳
  reviews/v0.3/              ユーザー意見、監査、欠落、提案、図
```

ドキュメントは会話の逐語録ではなく、保守に必要な設計情報を再構成したもの。正式な型・API・Schema・実装は未作成。レビュー段階のサンプルYAMLは提案にすぎない。
