# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## プロジェクト概要

マルチエージェントシステム（MAS）管理基盤。Claude Code の拡張機能（エージェント、スキル、コマンド）を体系的に管理・運用するためのリポジトリ。金融ニュース収集、週次レポート生成、記事執筆、ディープリサーチなどのワークフローを、100+エージェント、58スキル、24コマンドで構成。

## ディレクトリ構造

```
.claude/
├── agents/          # サブエージェント定義（100+）
├── commands/        # スラッシュコマンド定義（24）
├── skills/          # スキル定義（58）
├── rules/           # 共通ルール（全エージェント参照）
├── guidelines/      # 設計ガイドライン
├── templates/       # テンプレート
└── settings.json    # 権限・フック設定
docs/
├── plan/            # 計画書
```

## 言語・応答

- 全コミュニケーション: **日本語**
- コミットメッセージ: Conventional Commits（日本語 body）
- Issue/PR: 日本語

## ツールチェーン

- **パッケージ管理**: uv
- **リンター/フォーマッター**: Ruff
- **型チェック**: pyright
- **テスト**: pytest + Hypothesis
- **セキュリティ**: Bandit, pip-audit
- **pre-commit**: trailing-whitespace, end-of-file-fixer, check-yaml/toml/json, ruff, pyright, bandit, pip-audit

## MCP サーバー

filesystem, git, reddit, sequential-thinking, fetch, time, wikipedia, notion, sec-edgar-mcp, rss, slack, context7, tavily, playwright

## アーキテクチャ

### Agent Teams パターン

ワークフローは「リーダー + N チームメイト」構成で、Agent Teams API（TeamCreate/TaskCreate/SendMessage）で制御。

- **依存関係**: `addBlockedBy` による宣言的依存
- **データ受け渡し**: ファイルベース（`.tmp/` ディレクトリ、SendMessage はメタデータのみ）
- **エラーハンドリング**: `[FAILED]`/`[SKIPPED]` プレフィックス + description（`status: failed` は存在しない）
- **シャットダウン**: `shutdown_request` → `shutdown_response` プロトコル

移行済みワークフロー:
| ワークフロー | リーダー | コマンド |
|---|---|---|
| テスト作成 | `test-lead` | `/write-tests` |
| 週次レポート | `weekly-report-lead` | `/generate-market-report --weekly` |
| finance-research | `research-lead` | `/finance-research` |

### スキルプリロード

エージェントの frontmatter に `skills:` フィールドで SKILL.md を自動注入。継承なし（明示的指定必須）。推奨数: 0-2個。

### サブエージェントへのデータ渡し

**完全なデータ構造を維持**すること（`.claude/rules/subagent-data-passing.md` 参照）。JSON 形式必須、URL/published/title/summary は省略禁止。

## 主要コマンド一覧

### 開発

| コマンド | 用途 |
|---------|------|
| `/push` | コミット＋プッシュ |
| `/commit-and-pr` | PR 作成 |
| `/merge-pr <number>` | PR マージ |
| `/write-tests` | TDD テスト作成 |
| `/ensure-quality` | 品質チェック＋自動修正 |
| `/safe-refactor` | 安全なリファクタリング |
| `/troubleshoot` | デバッグ |
| `/scan` | セキュリティ検証 |
| `/analyze` | 多次元コード分析 |
| `/improve` | エビデンスベース改善 |

### プロジェクト管理

| コマンド | 用途 |
|---------|------|
| `/new-project` | プロジェクト作成 |
| `/plan-project` | リサーチ→設計→タスク分解 |
| `/issue` | Issue 作成 |
| `/issue-implement` | Issue 自動実装 |
| `/worktree` | 並列開発用 worktree 作成 |
| `/plan-worktrees` | 並列開発計画 |

### 金融コンテンツ

| コマンド | 用途 |
|---------|------|
| `/finance-full` | 記事作成全工程 |
| `/finance-research` | リサーチ |
| `/finance-edit` | 記事編集・批評 |
| `/generate-market-report` | 週次マーケットレポート |
| `/collect-finance-news` | ニュース収集 |
| `/dr-stock` | 個別銘柄分析 |
| `/dr-industry` | セクター分析 |

## 規約

### コーディング

- 型ヒント: Python 3.12+ / PEP 695（`list[str]`、`def first[T](...)`）
- Docstring: NumPy 形式
- 命名: PascalCase（クラス）、snake_case（関数/変数）、UPPER_SNAKE（定数）
- ログ: 全コードに `get_logger(__name__)` 必須
- アンカーコメント: `AIDEV-NOTE:`, `AIDEV-TODO:`, `AIDEV-QUESTION:`

### Git

- ブランチ: `feature/*`, `fix/*`, `refactor/*`, `docs/*`, `test/*`
- コミット: Conventional Commits（feat/fix/docs/style/refactor/perf/test/build/ci/chore）
- pre-push: 循環依存・ステータス不整合チェック

### エビデンスベース

主張には根拠を示す。禁止語: best, optimal, always, never → 推奨語: measured X, reduces X%, typically
