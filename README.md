# Agent-First Development Architecture

人間が仕様・設計の意思決定権を保持し、Agentが分析・設計・実装・検証を主体的に担う開発方法論の設計リポジトリ。

このリポジトリは設計対話をもとに再構成したもので、実装済みのフレームワークではない。既存手法を統合し、少ない確認で開発速度と掌握性を両立することを目指す。

- [設計の出発点](docs/history/origin.md)

- [v0.1 直列ワークフロー](docs/history/v0.1.md)
- [v0.2 クラスタリング](docs/history/v0.2.md)
- [現行アーキテクチャ v0.4](docs/architecture/overview.md)（承認済みの概念設計）
- [Control Plane](docs/governance/control-plane.md)
- [最新ユーザーレビュー](docs/reviews/v0.3/user-feedback.md)
- [現行の通し図と入出力](docs/architecture/overview.md#工程間の入出力) ／ [v0.3原案図](docs/reviews/v0.3/dataflow.html)
- [統合概念の監査](docs/reviews/v0.3/concept-audit.md)
- [既知の欠落 GAP-01〜13](docs/reviews/v0.3/known-gaps.md)
- [v0.3レビューの変更候補と採否 REV-01〜16](docs/reviews/v0.3/change-register.md)

## 現在地と再開方法

**現行の概念設計：v0.4（承認済み）。** 対象は `bd98335` までの設計本体と[工程間の通し確認](docs/reviews/v0.3/integration-check.md)。C1〜C5の成果物、3つのGate、Control Planeを含む。PM／Orchestrationの接続、リリース条件、正式Schema・詳細手順、実装は[後続の対象](HANDOFF.md#4-後続の詳細設計)とする。

最初に [HANDOFF.md](HANDOFF.md)、[AGENTS.md](AGENTS.md)、[意思決定台帳](docs/governance/decisions.md) を読む。過去の提案と検討経緯は [proposals.md](docs/reviews/v0.3/proposals.md) にある。

## Git履歴

| 版／時点 | コミットまたは変更 | 収録内容 |
|---|---|---|
| 初期 | `docs: 設計の起点と採用・不採用の思想を記録する` | BDD・DDD・TDDからの検討、Information Hiding / Deep Modules、MDD不採用 |
| `v0.1` | `docs(v0.1): 欲求から提供までの11工程とレビュー境界を定義する` | 各工程の入出力、レビュー観点、補完手法 |
| `v0.2` | `docs(v0.2): 5クラスタと3レビューゲートへ集約する` | クラスタリング、Deep Workflow、外部入力 |
| `v0.3` | `docs(v0.3): 開発手法の要素を統合し5クラスタとControl Planeを定義する` | 29プロセス、統合要素、外部入力、共通契約 |
| `v0.3-review` | `docs(review): v0.3を維持しユーザーレビューと13の欠落・16の変更候補を保存する` | レビュー、図、意味監査、GAP、REV、提案 |
| 引き継ぎ | `docs(handoff): 意思決定台帳とCodex向け保守手順を追加する` | AGENTS、HANDOFF、次に決める事項 |
| `v0.4`（概念設計を承認） | `bd98335` までの設計 | D-01〜35、工程間の入出力・承認・差し戻しの通し確認 |

```bash
git log --oneline --decorate
git show 647c362:docs/history/v0.1.md
git show 7553fa0:docs/history/v0.2.md
git show 17c4feb:docs/architecture/overview.md
git diff --stat 17c4feb 440bd8a
git show bd98335:docs/reviews/v0.3/integration-check.md
```

v0.1〜v0.3の履歴は過去の会話から再構成したもので、当時作られたコミットではない。v0.4の承認は概念設計に対するもので、GitタグやGitHub Releaseの作成、実装・製品提供は含まない。

## 構成

```text
AGENTS.md                    Agent向け指示
HANDOFF.md                   承認範囲、再開手順、後続の詳細設計
README.md                    入口、バージョン履歴
docs/
  history/                   出発点、v0.1、v0.2
  architecture/overview.md   v0.4概念設計
  clusters/                  各クラスタの入出力・要素・プロセス
  governance/                Control Plane、意思決定台帳
  reviews/v0.3/              ユーザー意見、監査、欠落、提案、図
```

ドキュメントは会話の逐語録ではなく、保守に必要な設計情報を再構成したもの。正式な型・API・Schema・実装は未作成。レビュー段階のサンプルYAMLは提案にすぎない。
