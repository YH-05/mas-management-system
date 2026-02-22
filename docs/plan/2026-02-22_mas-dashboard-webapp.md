# MAS Dashboard - 実装計画

## Context

マルチエージェントシステム（MAS）管理基盤には現在、96エージェント、57スキル、24コマンドが `.claude/` ディレクトリに Markdown + YAML frontmatter 形式で定義されている。これらの構成要素の可視化・管理・編集を行うWebダッシュボードが存在しない。

**目的**: エージェント/スキル/コマンドの一覧表示、依存関係グラフ可視化、ブラウザ上での編集、ワークフロー設計GUIを提供するNext.jsフルスタックWebアプリケーションを構築する。

**利用者**: 個人管理ツール / チーム共有 / 公開ショーケース
**デプロイ**: ローカルのみ（MVP）

---

## 技術スタック

| 区分 | 技術 |
|------|------|
| フレームワーク | Next.js 15 (App Router, RSC) |
| 言語 | TypeScript 5.x |
| スタイリング | Tailwind CSS 4 + shadcn/ui |
| グラフ可視化 | D3.js (force-directed) |
| ワークフローエディタ | @xyflow/react (React Flow) 12.x |
| マークダウンエディタ | CodeMirror 6 (@codemirror/lang-markdown, @codemirror/lang-yaml) |
| マークダウン描画 | react-markdown + remark-gfm + rehype-highlight |
| YAML パーサー | gray-matter |
| バリデーション | Zod |
| 全文検索 | MiniSearch |
| キャッシュ/DB | better-sqlite3 (ローカルSQLite) |
| GitHub連携 | @octokit/rest |
| 状態管理 | @tanstack/react-query 5 (サーバー状態) + Zustand 5 (クライアント状態) |
| コマンドパレット | cmdk |
| アイコン | lucide-react |

---

## プロジェクト構造

```
src/dashboard/
├── package.json
├── tsconfig.json
├── next.config.ts
├── tailwind.config.ts
├── .env.local.example
├── src/
│   ├── app/                          # Next.js App Router
│   │   ├── layout.tsx                # ルートレイアウト（サイドバー）
│   │   ├── page.tsx                  # ダッシュボードホーム
│   │   ├── globals.css
│   │   ├── agents/
│   │   │   ├── page.tsx              # エージェント一覧
│   │   │   └── [slug]/page.tsx       # エージェント詳細
│   │   ├── skills/
│   │   │   ├── page.tsx
│   │   │   └── [slug]/page.tsx
│   │   ├── commands/
│   │   │   ├── page.tsx
│   │   │   └── [slug]/page.tsx
│   │   ├── graph/page.tsx            # 依存関係グラフ
│   │   ├── workflows/
│   │   │   ├── page.tsx              # ワークフロー一覧
│   │   │   └── [slug]/page.tsx       # ワークフローエディタ
│   │   ├── editor/
│   │   │   └── [type]/[slug]/page.tsx # YAML/MDエディタ
│   │   └── api/                      # API Routes
│   │       ├── agents/route.ts
│   │       ├── agents/[slug]/route.ts
│   │       ├── skills/route.ts
│   │       ├── skills/[slug]/route.ts
│   │       ├── commands/route.ts
│   │       ├── commands/[slug]/route.ts
│   │       ├── graph/route.ts
│   │       ├── workflows/route.ts
│   │       ├── workflows/[slug]/route.ts
│   │       ├── search/route.ts
│   │       ├── repos/route.ts
│   │       ├── sync/route.ts
│   │       └── stats/route.ts
│   ├── components/
│   │   ├── ui/                       # shadcn/ui プリミティブ
│   │   ├── layout/                   # サイドバー、ヘッダー、テーマ
│   │   ├── agents/                   # エージェント固有コンポーネント
│   │   ├── skills/
│   │   ├── commands/
│   │   ├── graph/                    # D3依存関係グラフ
│   │   ├── workflow/                 # React Flowキャンバス
│   │   ├── editor/                   # CodeMirrorエディタ
│   │   └── search/                   # Cmd+K検索
│   ├── lib/
│   │   ├── parser/                   # frontmatterパーサー群
│   │   │   ├── frontmatter.ts
│   │   │   ├── agent-parser.ts
│   │   │   ├── skill-parser.ts
│   │   │   └── command-parser.ts
│   │   ├── graph/                    # 依存関係グラフ構築
│   │   │   ├── builder.ts
│   │   │   ├── layout.ts
│   │   │   └── types.ts
│   │   ├── workflow/                 # ワークフローDAG抽出
│   │   │   ├── extractor.ts
│   │   │   ├── serializer.ts
│   │   │   └── templates.ts
│   │   ├── data/                     # データソース抽象化
│   │   │   ├── source.ts             # インターフェース
│   │   │   ├── local-source.ts       # ローカルFS
│   │   │   ├── github-source.ts      # GitHub API
│   │   │   └── cache.ts              # SQLiteキャッシュ
│   │   ├── schema/                   # Zodスキーマ
│   │   │   ├── agent.ts
│   │   │   ├── skill.ts
│   │   │   ├── command.ts
│   │   │   └── workflow.ts
│   │   ├── search/                   # 全文検索エンジン
│   │   │   ├── indexer.ts
│   │   │   └── engine.ts
│   │   └── utils/
│   ├── hooks/                        # カスタムフック
│   ├── store/                        # Zustandストア
│   └── types/                        # 型定義
├── data/
│   └── cache.sqlite                  # SQLiteキャッシュ（gitignore）
└── scripts/
    └── seed-cache.ts                 # キャッシュ初期構築スクリプト
```

---

## データ層の設計

### Frontmatter スキーマ（Zodで定義）

**エージェント** (`.claude/agents/*.md`):
```typescript
const AgentSchema = z.object({
  name: z.string(),
  description: z.string(),
  model: z.string().optional().default('inherit'),
  color: z.string().optional(),
  skills: z.array(z.string()).optional().default([]),
  tools: z.array(z.string()).optional().default([]),
  permissionMode: z.array(z.string()).optional(),
});
```

**スキル** (`.claude/skills/*/SKILL.md`):
```typescript
const SkillSchema = z.object({
  name: z.string(),
  description: z.string(),
  'allowed-tools': z.string().optional(),
});
```

**コマンド** (`.claude/commands/*.md`):
```typescript
const CommandSchema = z.object({
  description: z.string(),
  'allowed-tools': z.string().optional(),
  'skill-preload': z.string().optional(),
});
```

### ファイル探索ロジック

- **エージェント**: `.claude/agents/` を再帰探索。サブディレクトリ（`deep-research/`, `ca-strategy/` 等）内の `.md` ファイルも対象。`__pycache__` 等は除外。
- **スキル**: `.claude/skills/*/SKILL.md` パターンで探索。
- **コマンド**: `.claude/commands/*.md` フラット探索。

### 依存関係の抽出方法

| 依存タイプ | 抽出元 | 検出方法 |
|-----------|--------|---------|
| Agent → Skill | frontmatter `skills:` | 直接パース |
| Command → Skill | frontmatter `skill-preload:` | 直接パース |
| Command → Agent | body内の `subagent_type` 参照 | 正規表現 |
| Agent → Agent | body内の `blockedBy`, `Task(subagent_type:)` | 正規表現 |
| Agent → Rule | body内の `.claude/rules/` パス参照 | パス正規表現 |

### キャッシュ戦略（ハイブリッド）

- **L1**: インメモリ Map（プロセス内、TTL: 5分）
- **L2**: SQLite（永続化、リスタート耐性）
  - テーブル: `entities`, `search_index`, `graph_edges`, `repositories`
- **無効化**: ファイルmtime比較 + `/api/sync` による全再構築

---

## 主要画面の設計

### サイドバーナビゲーション

```
[MAS Dashboard]
─────────────
Dashboard       (/)
Agents          (/agents)        [96]
Skills          (/skills)        [57]
Commands        (/commands)      [24]
─────────────
Graph           (/graph)
Workflows       (/workflows)
─────────────
Editor          (/editor)
Settings        (/settings)
```

### ダッシュボードホーム (`/`)

- サマリカード: エージェント数、スキル数、コマンド数、ルール数
- カテゴリ別分布チャート
- 最近の変更一覧（ファイル更新日時ベース）
- 主要ワークフローへのクイックリンク

### 一覧ページ (`/agents`, `/skills`, `/commands`)

- グリッド/テーブル切り替えビュー
- フィルターサイドバー: カテゴリ、色、スキル有無、モデル
- 全文検索バー（名前 + 説明 + body）
- ソート: 名前、カテゴリ、スキル数
- カード表示: 名前、説明、色バッジ、スキルタグ

### 詳細ページ (`/agents/[slug]`)

- frontmatter フィールドの構造化表示
- Markdown body の描画
- 関連エンティティ: 使用スキル、このエージェントを呼び出すコマンド
- ミニ依存関係グラフ（直接的な接続のみ）
- 「編集」ボタン → エディタへ遷移

### 依存関係グラフ (`/graph`)

- 全画面インタラクティブ force-directed グラフ
- ノード形状で種類を区別: 丸(Agent)、ダイヤ(Skill)、四角(Command)、三角(Rule)
- ノード色はエージェントの `color` フィールドと連動
- エッジスタイルで依存タイプを区別
- フィルタパネル: ノードタイプ表示/非表示、カテゴリフィルタ
- クリック: 接続のハイライト + ツールチップ
- ダブルクリック: 詳細ページへ遷移
- ズーム/パン操作

### ワークフローデザイナー (`/workflows`)

- 検出済みワークフロー一覧（test-team, weekly-report-team, research-team）
- React Flow キャンバスでDAG表示
- 左サイドバー: ドラッグ可能なエージェントパレット
- 右パネル: 選択ノードのプロパティ
- ツールバー: 自動レイアウト、エクスポート、保存
- エクスポート: React Flow → Agent Teams YAML 設定

### YAML/MD エディタ (`/editor/[type]/[slug]`)

- 2ペインレイアウト: 左=フォーム+コードエディタ、右=ライブプレビュー
- 上部: frontmatter フィールドの構造化フォーム（タイプ別）
- 下部: CodeMirror Markdownエディタ
- プレビュー: シンタックスハイライト付きMarkdown描画
- バリデーションパネル: スキーマ検証エラー/警告

---

## API エンドポイント

### CRUD（エージェント/スキル/コマンド共通パターン）

| Method | Path | 説明 |
|--------|------|------|
| GET | `/api/{type}` | 一覧（`?q=&category=&sort=&page=&limit=`） |
| GET | `/api/{type}/[slug]` | 詳細（frontmatter + body + 関連エンティティ） |
| POST | `/api/{type}` | 新規作成 |
| PUT | `/api/{type}/[slug]` | 更新 |
| DELETE | `/api/{type}/[slug]` | 削除 |

### グラフ/ワークフロー/検索

| Method | Path | 説明 |
|--------|------|------|
| GET | `/api/graph` | 依存関係グラフ全体（`?types=&category=&depth=`） |
| GET | `/api/graph/[type]/[slug]` | エンティティ別サブグラフ |
| GET | `/api/workflows` | 検出済みワークフロー一覧 |
| GET | `/api/workflows/[slug]` | ワークフローDAG構造 |
| PUT | `/api/workflows/[slug]` | ワークフロー保存 |
| POST | `/api/workflows/[slug]/export` | Agent Teams YAML エクスポート |
| GET | `/api/search?q=` | 全文検索 |

### システム

| Method | Path | 説明 |
|--------|------|------|
| GET | `/api/repos` | リポジトリ一覧 |
| POST | `/api/repos` | リポジトリ追加 |
| POST | `/api/sync` | 全再同期・キャッシュ再構築 |
| GET | `/api/stats` | ダッシュボード統計 |

---

## 実装フェーズ

### Phase 1: 基盤構築 (Week 1-2)

**目標**: プロジェクト初期化、データパーサー、基本一覧表示

1. `src/dashboard/` に Next.js プロジェクト初期化（TypeScript, Tailwind, ESLint）
2. shadcn/ui コンポーネントセットアップ
3. frontmatter パーサー実装（gray-matter + Zod バリデーション）
4. ファイル探索ロジック実装（再帰的サブディレクトリ対応）
5. ローカルファイルシステムデータソース実装
6. SQLite キャッシュ層実装（better-sqlite3）
7. API Routes: `GET /api/agents`, `GET /api/skills`, `GET /api/commands`
8. サイドバーレイアウト、ルーティング、テーマプロバイダー
9. 一覧ページ（カード表示）
10. 詳細ページ（Markdown描画）

**成果物**: 全3エンティティタイプの一覧 + 詳細ページが動作

### Phase 2: 検索・フィルタリング (Week 2-3)

**目標**: 全文検索、カテゴリフィルタ、Cmd+K コマンドパレット

1. MiniSearch インデックス構築
2. 検索 API エンドポイント
3. カテゴリ抽出ロジック
4. フィルターサイドバーコンポーネント
5. Cmd+K コマンドパレット（cmdk）
6. データテーブル（ソート、ページネーション）
7. グリッド/リスト切り替え
8. バッジ、色インジケーター、スキルタグ

### Phase 3: 依存関係グラフ (Week 3-4)

**目標**: インタラクティブ依存関係グラフ

1. 依存関係抽出（frontmatter + body正規表現）
2. グラフデータ構造・レイアウト計算
3. `GET /api/graph` エンドポイント
4. D3 force-directed グラフコンポーネント
5. ノードタイプ別形状・色
6. エッジタイプ別線スタイル
7. インタラクション（ズーム、パン、クリック、ハイライト）
8. フィルタパネル
9. 詳細ページ用ミニグラフ
10. ダブルクリックナビゲーション

### Phase 4: YAML/MD エディタ (Week 4-5)

**目標**: ブラウザ上での作成・編集機能

1. CodeMirror Markdown + YAML エディタ
2. frontmatter フォームコンポーネント（タイプ別フィールド）
3. ライブ Markdown プレビュー
4. スプリットペインレイアウト
5. Zod バリデーションパネル
6. シリアライゼーション（構造化データ → YAML + Markdown）
7. 書き込み API Routes（PUT, POST）
8. ローカルファイルシステム書き込み
9. キャッシュ無効化
10. 新規作成フロー

### Phase 5: ワークフローデザイナー (Week 5-7)

**目標**: ノードベースのワークフローエディタ

1. リーダーエージェントからのワークフローDAG抽出
   - `research-lead.md`: 5フェーズ12タスクの複雑DAG
   - `test-lead.md`: 並列マージパターン（4タスク）
   - `weekly-report-lead.md`: 直列パイプライン（6タスク）
2. React Flow キャンバス + カスタムエージェントノード
3. 左サイドバー（ドラッグ可能エージェントパレット）
4. ノードプロパティパネル
5. エッジ作成（blockedBy 関係）
6. DAG 自動レイアウトアルゴリズム
7. エクスポート: React Flow → Agent Teams YAML
8. ワークフロー永続化（保存/読み込み）
9. ワークフロー一覧ページ
10. テンプレート（parallel-merge, serial, complex DAG）

### Phase 6: GitHub連携・仕上げ (Week 7-8)

**目標**: マルチリポジトリ対応、UXブラッシュアップ

1. GitHub データソース実装（Octokit）
2. リポジトリ設定UI
3. GitHub経由の書き込み（コミット作成）
4. リポジトリセレクター
5. パフォーマンス最適化（SSR, コード分割）
6. エラーバウンダリ
7. ローディングステート・スケルトン
8. アクセシビリティ
9. 統合テスト

---

## リスク評価と対策

| リスク | 深刻度 | 対策 |
|--------|--------|------|
| ワークフローDAG抽出の複雑さ | 高 | マルチ戦略: frontmatter→ASCII art→body正規表現→手動定義フォールバック |
| エージェントファイルのネスト構造 | 中 | 再帰探索 + YAML frontmatter有無でバリデーション |
| 大容量ファイル（research-lead: 2000行） | 中 | frontmatterのみ先行パース、body遅延読み込み |
| GitHub API レート制限 | 中 | ETagベース条件付きリクエスト + Git Trees API バッチ取得 |
| React Flow大規模DAGパフォーマンス | 低 | dagre自動レイアウト + サブワークフロー折りたたみ |

---

## 重要な参照ファイル

| ファイル | 用途 |
|---------|------|
| `.claude/agents/research-lead.md` | 最も複雑なワークフロー（5フェーズ12タスク）。DAG抽出ロジックの主要テストケース |
| `.claude/agents/test-lead.md` | 並列マージパターンの参照実装 |
| `.claude/agents/weekly-report-lead.md` | 直列パイプラインパターンの参照実装 |
| `.claude/settings.json` | 権限設定。Task(subagent_type:*) パターンからエージェント間参照を抽出可能 |
| `.claude/agents.md` | 全96エージェントのカテゴリ別インデックス。カテゴリ分類ロジックの参照元 |

---

## 検証方法

1. **データパーサー**: 全96エージェント、57スキル、24コマンドのパースが成功することを確認
2. **一覧・検索**: 各エンティティタイプの一覧表示、フィルタリング、全文検索が動作
3. **依存関係グラフ**: `test-lead` → `tdd-development` スキルの接続が表示されること
4. **エディタ**: エージェントを編集 → 保存 → 一覧に反映されること
5. **ワークフロー**: 3つの既存ワークフロー（test-team, weekly-report-team, research-team）のDAGが正しく描画されること
6. **起動方法**: `cd src/dashboard && npm run dev` → `http://localhost:3000`
