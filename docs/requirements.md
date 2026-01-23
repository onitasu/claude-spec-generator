# ClaudeKit Builder - Requirements (SSOT)

> **このファイルは Single Source of Truth（SSOT）です。**
> 他のドキュメントと矛盾がある場合、このファイルを優先してください。

---

## 1. 目的と背景

### 1.1 目的
- ユーザーの自然言語要望から、**Claude Code 向けの設計書（3ファイル）**を生成する
- 設計書に基づいて **`.claude` 一式と `CLAUDE.md`** を構築する
- 各プロジェクトは `output/<project-name>/` に独立して配置される

### 1.2 成功条件（Definition of Success）
1. `/spec-generate [要望]` で3ファイル（要件・実装指示・参照リンク）が生成される
2. ユーザー確認後、`/spec-build-claude` で `.claude` 一式が生成される
3. 成果物は `output/<project-name>/` に配置され、独立したプロジェクトとして利用可能

---

## 2. 出力構造

### 2.1 成果物フォルダ構成
```
output/
└── <project-name>/
    ├── .claude/
    │   ├── commands/*.md       # カスタムスラッシュコマンド
    │   ├── skills/*/SKILL.md   # 専門スキル
    │   ├── rules/*.md          # 強制ルール
    │   └── settings.json       # フック設定（必要な場合のみ）
    ├── CLAUDE.md               # プロジェクト指示の最上位
    ├── README.md               # プロジェクト概要
    └── context/                # 背景情報・参照資料
        ├── requirements.md     # 要件定義書（SSOT）
        ├── implementation.md   # 実装指示書
        └── references.md       # 参照リンク集
```

### 2.2 context/ フォルダの役割
- `context/` には設計フェーズで生成した3ファイルを配置
- Claude Code がプロジェクトで作業する際の**一次情報**として参照される
- ユーザーが追加の背景資料を配置してもよい

---

## 3. Claude Code 構成要素

### 3.1 構成要素一覧

| 要素 | 配置場所 | 用途 | 生成条件 |
|------|---------|------|---------|
| **Commands** | `.claude/commands/*.md` | ユーザーが `/xxx` で呼び出す操作 | 必須 |
| **Skills** | `.claude/skills/*/SKILL.md` | 専門知識・ガイドライン | 必要に応じて |
| **Rules** | `.claude/rules/*.md` | 常に適用される制約 | 必須 |
| **Hooks** | `.claude/settings.json` | ツール実行前後の自動処理 | 必要に応じて |
| **Sub-agents** | Task ツールで動的に | 並列実行が必要な重いタスク | 必要に応じて |
| **MCP** | `.claude/settings.json` | 外部サービス連携 | 必要に応じて |

### 3.2 使い分け判断フロー（重要）

**最重要原則**: コンテキストを圧縮する機能を使い、拡張しない

```
タスクを実行する必要がある
  ↓
  ├─ 毎回必ず実行する？
  │   YES → Hooks
  │   NO ↓
  │
  ├─ プロジェクト全体のルール？（1ページ以内）
  │   YES → CLAUDE.md
  │   NO ↓
  │
  ├─ 詳細なルールセット？（複数ページ）
  │   YES → Rules
  │   NO ↓
  │
  ├─ ドメイン知識や特定ワークフロー？（時々使う）
  │   YES → Skills
  │   NO ↓
  │
  ├─ 大規模調査や専門タスク？（コンテキスト隔離）
  │   YES → Sub-agents
  │   NO ↓
  │
  ├─ 外部サービス連携？
  │   YES → MCP
  │   NO ↓
  │
  └─ コミュニティソリューションがある？
      YES → Plugins（配布形式）
      NO → 直接会話で指示
```

### 3.3 各要素の詳細

#### CLAUDE.md（プロジェクト設定）
- **用途**: 全セッション開始時にClaudeが読み込むプロジェクトの慣習・ルール
- **配置**: `CLAUDE.md`（プロジェクトルート）
- **いつ使うか**:
  - Claudeが推測できないBashコマンド
  - デフォルトと異なるコードスタイル
  - テスト方法と推奨ランナー
  - リポジトリのエチケット
- **ベストプラクティス**:
  - 簡潔に保つ（1ページ以内）
  - コードを見ればわかることは書かない
  - 変更頻度の低い情報のみ

#### Commands（コマンド）
- **用途**: ユーザーが `/xxx` で明示的に呼び出す操作
- **例**: `/build`, `/test`, `/deploy`, `/review`
- **特徴**:
  - ユーザーの意図で実行される
  - 引数を受け取れる（`$ARGUMENTS`）
  - Plugins の場合は `/plugin-name:command` 形式

#### Skills（スキル）
- **用途**: 特定ドメインの知識や再利用可能なワークフロー（必要な時だけ読み込む）
- **配置**: `.claude/skills/[skill-name]/SKILL.md`
- **いつ使うか**:
  - 時々しか関連しないドメイン知識
  - 直接呼び出す複雑なワークフロー
  - 頻繁に変更される情報
- **例**:
  - `fix-issue` - GitHubイシュー修正ワークフロー
  - `code-review` - コードレビューチェックリスト
  - `deployment` - デプロイ手順
- **特徴**:
  - オンデマンド読み込み（コンテキストを圧縮）
  - `allowed-tools` で使用可能ツールを制限可能
  - frontmatter で設定（name, description, allowed-tools等）
- **CLAUDE.md/Rulesとの使い分け**:
  - Skills: オンデマンド読み込み、長文OK
  - CLAUDE.md/Rules: 毎回読み込み、簡潔に

#### Rules（ルール）
- **用途**: CLAUDE.mdよりも詳細で、カテゴリ別に整理されたルール
- **配置**: `.claude/rules/*.md`
- **いつ使うか**:
  - ルールが複雑でCLAUDE.mdに書ききれない
  - カテゴリ別に管理したい
  - チーム全体で共有するルールセット
- **例**:
  - `source-of-truth.md` - ドキュメント管理ルール
  - `coding-standards.md` - コーディング規約
  - `testing-policy.md` - テスト方針
- **CLAUDE.mdとの使い分け**:
  - CLAUDE.md: 簡潔な指示（1ページ以内）
  - Rules: 詳細なルール（複数ページ可）

#### Hooks（フック）
- **用途**: 特定のイベント発生時に、**例外なく必ず実行**される処理
- **配置**: `.claude/settings.json` の `hooks` セクション
- **いつ使うか**:
  - 必ず実行すべき処理（例外なし）
  - 編集後の自動リント
  - 保護されたフォルダへの書き込みブロック
  - pre-commit検証
- **種類**:
  - `PreToolUse`: ツール実行前（検証、確認プロンプト）
  - `PostToolUse`: ツール実行後（リント、ビルド、テスト）
  - `PrePromptSubmit`: プロンプト送信前
  - `Stop`: セッション終了時
- **Hookアクション**:
  - `command`: シェルコマンド実行
  - `confirm`: ユーザー確認
  - `block`: 実行をブロック
- **Skillsとの使い分け**:
  - Hooks: 自動実行（保証）、イベント駆動、例外なし
  - Skills: 手動呼び出し、オンデマンド、柔軟性あり

#### Sub-agents（サブエージェント）
- **用途**: 独立したコンテキストウィンドウで、タスク固有のワークフローを実行
- **配置**: `.claude/agents/[agent-name].md`
- **いつ使うか**:
  - 大規模なコードベース調査
  - 多数のファイルを読む調査
  - 専門的な焦点が必要なタスク
  - メインコンテキストを汚したくない
- **主な利点**:
  - コンテキストを保持（メイン会話と隔離）
  - 制約を強制（使用可能ツールを制限）
  - 動作を特化（ドメイン向けシステムプロンプト）
  - コストを制御（高速で安価なモデルにルーティング）
- **組み込みSub-agents**:
  - `Explore`: コードベース検索・分析（Haikuモデル）
  - `Plan`: プランモード中の調査
  - `General-purpose`: 複雑なマルチステップタスク
- **特徴**:
  - Task ツールで起動
  - frontmatter で設定（name, description, tools, model等）
  - フォアグラウンド/バックグラウンド実行可能
  - 権限モード設定可能（default, acceptEdits, bypassPermissions等）

#### MCP（Model Context Protocol）
- **用途**: 外部サービスとの連携
- **配置**: `.claude/settings.json` の `mcpServers` セクション
- **いつ使うか**:
  - GitHubイシュー・PR統合
  - データベースクエリ
  - デザインファイル（Figma）
  - モニタリング・可観測性データ
  - イシュートラッカー統合
- **主要なMCPサーバー**:
  - `@modelcontextprotocol/server-github` - GitHub統合
  - `@modelcontextprotocol/server-postgres` - PostgreSQL
  - `@modelcontextprotocol/server-sqlite` - SQLite
  - `@modelcontextprotocol/server-filesystem` - ファイルシステム
  - `@modelcontextprotocol/server-slack` - Slack統合
- **特徴**:
  - 外部データソースへのアクセスを提供
  - 環境変数で認証情報を管理

#### Plugins（プラグイン）
- **用途**: Skills, Hooks, MCP, Sub-agentsをバンドルしたインストール可能なユニット
- **配置**: `.claude-plugin/plugin.json` + 各種ファイル
- **いつ使うか**:
  - コミュニティ検証済みソリューション
  - 複数プロジェクトで再利用
  - チーム・コミュニティと共有
  - バージョン管理・更新が必要
- **スタンドアロン（`.claude/`）との違い**:
  - Plugin: `/plugin-name:command` 形式、名前空間あり
  - Standalone: `/command` 形式、名前空間なし
- **使い分け**:
  - 複数プロジェクトで再利用 → Plugin
  - 単一プロジェクト専用 → Standalone
  - 短いコマンド名が必要 → Standalone

### 3.4 コンテキスト管理戦略（重要）

**最重要原則**: コンテキストを圧縮する機能を使い、拡張しない

Claude Codeの最も重要な制約は**コンテキストウィンドウ管理**です。

| 問題 | 解決策 |
|------|--------|
| 会話が長くなりすぎる | `/clear` または `/compact` |
| 大規模な調査が必要 | **Sub-agents** で隔離 |
| 繰り返し同じ指示をする | **CLAUDE.md** で永続化 |
| ドメイン知識が必要 | **Skills** でオンデマンド読み込み |
| 毎回同じチェックをする | **Hooks** で自動化 |

**設計原則**:
- CLAUDE.md は1ページ以内に収める
- 頻繁に参照されない情報は Skills に移動
- 大規模調査は Sub-agents で実行
- 自動化できる処理は Hooks で実装

### 3.5 生成時の考慮事項

要件ヒアリング時に以下を確認：

| 確認項目 | 対応する構成要素 |
|---------|----------------|
| プロジェクト全体のルールは？（1ページ以内） | CLAUDE.md |
| 詳細なルールセットが必要か？ | Rules |
| どんな操作をコマンドで呼び出したいか？ | Commands |
| 時々使うドメイン知識やワークフローは？ | Skills |
| 必ず実行すべき自動チェックは？ | Hooks |
| 大規模調査や専門タスクがあるか？ | Sub-agents |
| 外部サービスとの連携が必要か？ | MCP |
| 複数プロジェクトで再利用するか？ | Plugins |

### 3.6 配置場所と優先度

```
優先度（高い順）:
1. .claude/settings.local.json  # 個人設定（.gitignore）
2. .claude/settings.json        # プロジェクト設定（git管理）
3. CLAUDE.local.md             # 個人設定（.gitignore）
4. CLAUDE.md                   # プロジェクト設定（git管理）
5. .claude/rules/*.md          # ルール定義
6. .claude/skills/*/SKILL.md   # スキル定義
7. .claude/agents/*.md         # サブエージェント定義
8. ~/.claude/settings.json     # グローバル設定
9. ~/.claude/CLAUDE.md         # グローバル設定
```

---

## 4. ClaudeKit Builder コマンド要件

### 4.1 メインコマンド
| コマンド | 説明 |
|---------|------|
| `/spec-generate [要望]` | 自然言語要望から3ファイルを生成する |
| `/spec-build-claude` | 3ファイルに基づいて `.claude` 一式を構築する |

### 4.2 コマンドフロー
```
/spec-generate [要望]
    ↓
1. プロジェクト名を決定（質問 or 自動推定）
2. 要望を要約し、不足項目を質問
3. Reference Links を収集（WebSearch/WebFetch）
4. output/<project-name>/context/ に3ファイルを生成
5. ユーザーに確認を依頼
    ↓
/spec-build-claude
    ↓
1. context/requirements.md を読み込み
2. ユーザー確認（未確認の場合）
3. .claude/ 一式を生成
4. CLAUDE.md を生成
5. README.md を生成
```

---

## 5. 生成ファイル仕様

### 5.1 requirements.md（要件定義書）
**配置**: `output/<project-name>/context/requirements.md`

**必須項目**:
- 目的と背景
- 対象ユーザー
- 主要フロー（ユーザーが行う操作の流れ）
- 必須コマンド・スキル仕様
- 制約・禁止事項
- データモデル・状態管理（必要な場合）
- 生成物と配置ルール
- 外部システム連携（必要な場合）

### 5.2 implementation.md（実装指示書）
**配置**: `output/<project-name>/context/implementation.md`

**必須項目**:
- 参照順位（SSOTが最優先であることを明記）
- 実装順序
- 禁止事項
- 品質基準

### 5.3 references.md（参照リンク集）
**配置**: `output/<project-name>/context/references.md`

**必須項目**:
- Claude Code 公式ドキュメント（必須）
- 外部システムの公式ドキュメント（該当する場合）
- 各リンクの収集理由

### 5.4 settings.json（設定ファイル）
**配置**: `output/<project-name>/.claude/settings.json`

**生成条件**: Hooks または MCP が必要な場合のみ

**構造**:
```json
{
  "version": "1.0",
  "hooks": {
    "PreToolUse": [...],
    "PostToolUse": [...],
    "PrePromptSubmit": [...]
  },
  "mcpServers": {
    "server-name": {
      "command": "...",
      "args": [...],
      "env": {...}
    }
  }
}
```

**Hooks の定義**:
- `matcher`: ツール名のパターン（例: "Edit|Write", "Bash"）
- `path`: パスパターン（例: "spec/**"）
- `hooks`: アクションの配列
  - `type`: "command", "confirm", "block"
  - `command`: 実行するコマンド
  - `message`: 確認メッセージ

**MCP の定義**:
- `command`: 実行コマンド
- `args`: 引数の配列
- `env`: 環境変数

### 5.5 生成ファイルテンプレート

以下は S2_BuildClaudeSystem が参照すべき各コンポーネントの具体的なテンプレートです。

#### 5.5.1 Commands テンプレート

**配置**: `output/<project-name>/.claude/commands/[command-name].md`

**テンプレート**:
```markdown
---
description: コマンドの簡潔な説明（1行）
---

# /[command-name]

## Purpose
このコマンドの目的を明確に記述する。

## Inputs
- $ARGUMENTS: 引数の説明（任意）

## Steps
1. ステップ1の説明
2. ステップ2の説明
3. ステップ3の説明

## Updates
- 更新されるファイル一覧
- 生成されるファイル一覧

## Important
- 重要な注意事項
- 必ず守るべき制約
```

**例**:
```markdown
---
description: 要件定義書から実装計画を生成する
---

# /generate-plan

## Purpose
要件定義書（requirements.md）を読み込み、実装計画を自動生成する。

## Inputs
- $ARGUMENTS: 対象ファイルパス（省略時は ./requirements.md）

## Steps
1. 要件定義書を読み込む
2. 機能一覧を抽出する
3. 実装順序を決定する
4. plan.md に出力する

## Updates
- plan.md

## Important
- 要件定義書が存在しない場合はエラーを返す
- 既存の plan.md がある場合は上書き確認を行う
```

#### 5.5.2 Skills テンプレート

**配置**: `output/<project-name>/.claude/skills/[skill-name]/SKILL.md`

**テンプレート**:
```markdown
---
name: skill-name
description: スキルの説明（Claudeが委譲判断に使用）
allowed-tools:
  - Read
  - Grep
  - Glob
  - Write
  - Edit
---

# [Skill名]

## Goal
このスキルが達成すべき目標を明確に記述する。

## Inputs
- input1: 入力の説明
- input2: 入力の説明（任意）

## Steps
1. ステップ1の説明
2. ステップ2の説明
3. ステップ3の説明

## Outputs
- 生成されるファイル
- 返却される情報

## Quality Checks
- [ ] チェック項目1
- [ ] チェック項目2
- [ ] チェック項目3

## Important
- 重要な注意事項
- 必ず守るべき制約
```

**frontmatter 必須フィールド**:
- `name` (必須): スキル識別子（ファイル名と一致）
- `description` (必須): Claudeが委譲判断に使用する説明
- `allowed-tools` (任意): 使用可能ツールのリスト（省略時は全ツール使用可能）

**例**:
```markdown
---
name: code-review
description: コードレビューチェックリストに基づいてコードレビューを実行する
allowed-tools:
  - Read
  - Grep
  - Glob
---

# Code Review

## Goal
プルリクエストのコードを体系的にレビューし、改善点を指摘する。

## Inputs
- target_files: レビュー対象ファイルのリスト（任意、省略時は変更ファイル全て）

## Steps
1. 変更ファイルを特定する（git diff）
2. 各ファイルをチェックリストに基づいてレビュー
3. 改善点を箇条書きで列挙
4. 優先度を付けて報告

## Outputs
- レビュー結果レポート（Markdown形式）

## Quality Checks
- [ ] セキュリティ脆弱性チェック
- [ ] パフォーマンス問題チェック
- [ ] コーディング規約準拠チェック
- [ ] テストカバレッジ確認

## Important
- 建設的なフィードバックを心がける
- 重大な問題は明確に指摘する
```

#### 5.5.3 Sub-agents テンプレート

**配置**: `output/<project-name>/.claude/agents/[agent-name].md`

**テンプレート**:
```markdown
---
name: agent-name
description: エージェントの説明と自動委任条件
tools: Read, Grep, Glob, Bash
model: haiku
permissionMode: default
skills:
  - skill-name
---

# [Agent名]

あなたは[役割]です。呼び出されたときは以下の手順で作業してください：

1. [ステップ1の詳細]
2. [ステップ2の詳細]
3. [ステップ3の詳細]

## 重要な原則
- 原則1: 説明
- 原則2: 説明
- 原則3: 説明

## チェックリスト
- [ ] 確認項目1
- [ ] 確認項目2
- [ ] 確認項目3

## 禁止事項
- 禁止事項1
- 禁止事項2
```

**frontmatter 必須フィールド**:
- `name` (必須): エージェント識別子
- `description` (必須): Claudeが委譲判断に使用する説明
- `tools` (任意): 使用可能ツール（カンマ区切り、省略時は全ツール）
- `model` (任意): sonnet, opus, haiku, inherit（省略時は inherit）
- `permissionMode` (任意): default, acceptEdits, dontAsk, bypassPermissions, plan
- `skills` (任意): プリロードするSkillsのリスト

**例**:
```markdown
---
name: security-analyzer
description: セキュリティ脆弱性を分析し、報告書を生成する。コードベース全体のセキュリティチェックが必要な場合に自動で委譲される
tools: Read, Grep, Glob
model: haiku
permissionMode: default
---

# Security Analyzer

あなたはセキュリティ専門家です。呼び出されたときは以下の手順で作業してください：

1. コードベース全体を走査し、セキュリティ上の問題がありそうなパターンを検索する
2. 発見した問題を OWASP Top 10 に基づいて分類する
3. 各問題の深刻度（Critical, High, Medium, Low）を判定する
4. 修正方法を具体的に提案する
5. レポートを Markdown 形式で生成する

## 重要な原則
- 原則1: False Positive を減らすため、コンテキストを十分に確認する
- 原則2: 深刻度判定は保守的に行う（疑わしい場合は高めに評価）
- 原則3: 修正提案は具体的なコード例を含める

## チェックリスト
- [ ] SQL Injection のチェック
- [ ] XSS のチェック
- [ ] CSRF のチェック
- [ ] 認証・認可の問題チェック
- [ ] 機密情報の漏洩チェック
- [ ] 安全でない暗号化のチェック

## 禁止事項
- 実際にファイルを変更しない（Read のみ使用）
- 外部サービスへの接続を試みない
```

#### 5.5.4 Rules テンプレート

**配置**: `output/<project-name>/.claude/rules/[category].md`

**テンプレート**:
```markdown
# [ルールカテゴリ名]

## 原則
[基本原則を簡潔に記載]

## ルール

### 1. [ルール名]
[詳細説明]

**例**:
- 良い例
- 悪い例

### 2. [ルール名]
[詳細説明]

**例**:
- 良い例
- 悪い例

## チェックリスト
- [ ] チェック項目1
- [ ] チェック項目2
- [ ] チェック項目3

## 例外
[例外ケースがあれば記載]
```

**例**:
```markdown
# Coding Standards

## 原則
コードは読みやすさと保守性を最優先する。

## ルール

### 1. 命名規則
- 変数名: camelCase
- 関数名: camelCase
- クラス名: PascalCase
- 定数: UPPER_SNAKE_CASE

**例**:
- 良い例: `const MAX_RETRY_COUNT = 3`
- 悪い例: `const maxRetryCount = 3`

### 2. コメント
- 複雑なロジックには必ずコメントを付ける
- WHYを説明する（WHATは自明であるべき）

**例**:
- 良い例: `// キャッシュを無効化して最新データを取得`
- 悪い例: `// データを取得`

### 3. エラーハンドリング
- すべての非同期処理にエラーハンドリングを実装する
- エラーメッセージはユーザーフレンドリーに

## チェックリスト
- [ ] 命名規則に準拠している
- [ ] 適切なコメントが付いている
- [ ] エラーハンドリングが実装されている
- [ ] テストが書かれている

## 例外
プロトタイプやスパイクコードでは、一部ルールを緩和してもよい（ただし本番コードにマージする前に修正）。
```

#### 5.5.5 settings.json テンプレート（Hooks + MCP）

**配置**: `output/<project-name>/.claude/settings.json`

**テンプレート**:
```json
{
  "version": "1.0",
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "path": "protected/**",
        "hooks": [
          {
            "type": "confirm",
            "message": "⚠️ 保護されたフォルダを変更します。よろしいですか？"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "npm run lint -- --fix {{file_path}}",
            "description": "自動リント実行"
          }
        ]
      },
      {
        "matcher": "Edit|Write",
        "path": "src/**/*.ts",
        "hooks": [
          {
            "type": "command",
            "command": "npm run typecheck",
            "description": "型チェック実行"
          }
        ]
      }
    ],
    "PrePromptSubmit": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "git status --short",
            "description": "変更ファイル一覧を表示"
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "npm run build",
            "description": "セッション終了時にビルド実行"
          }
        ]
      }
    ]
  },
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"
      }
    },
    "sqlite": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-sqlite"],
      "env": {
        "SQLITE_DB_PATH": "./db/data.sqlite"
      }
    },
    "postgres": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres"],
      "env": {
        "POSTGRES_CONNECTION_STRING": "${DATABASE_URL}"
      }
    }
  }
}
```

**Hooks の種類**:
- `PreToolUse`: ツール実行前（検証、確認プロンプト、ブロック）
- `PostToolUse`: ツール実行後（リント、ビルド、テスト）
- `PrePromptSubmit`: プロンプト送信前（コンテキスト追加）
- `Stop`: セッション終了時（クリーンアップ、ビルド）

**Hook アクション**:
- `type: command`: シェルコマンド実行
- `type: confirm`: ユーザー確認ダイアログ
- `type: block`: 実行をブロック

**利用可能な変数**:
- `{{file_path}}`: ツールが操作したファイルパス
- その他の変数は Hook の種類により異なる

#### 5.5.6 plugin.json テンプレート（Plugin 形式）

**配置**: `output/<project-name>/.claude-plugin/plugin.json`

**テンプレート**:
```json
{
  "name": "project-name",
  "version": "1.0.0",
  "description": "プラグインの簡潔な説明",
  "author": {
    "name": "Author Name",
    "email": "author@example.com",
    "url": "https://example.com"
  },
  "repository": {
    "type": "git",
    "url": "https://github.com/username/repo"
  },
  "keywords": ["keyword1", "keyword2", "keyword3"],
  "skills": ["skill1", "skill2"],
  "agents": ["agent1", "agent2"],
  "hooks": true,
  "mcp": ["server-name"]
}
```

**必須フィールド**:
- `name` (必須): プラグイン識別子（コマンドの名前空間に使用）
- `version` (必須): セマンティックバージョニング（例: "1.0.0"）
- `description` (必須): プラグインマネージャーに表示される説明

**任意フィールド**:
- `author`: 作者情報（name, email, url）
- `repository`: リポジトリ情報（type, url）
- `keywords`: 検索用キーワード
- `skills`: 含まれる Skills のリスト
- `agents`: 含まれる Sub-agents のリスト
- `hooks`: Hooks が含まれるか（boolean）
- `mcp`: MCP サーバーのリスト

**注意**:
- Plugin 形式の場合、コマンド呼び出しは `/plugin-name:command-name` 形式
- `commands/`, `skills/`, `rules/`, `agents/` は `.claude-plugin/` の外部に配置

---

## 6. ClaudeKit Builder スキル要件

### 6.1 S1_GenerateSpecDocs
**目的**: 自然言語要望から3ファイルを生成する

**入力**:
- user_request (freeform)
- project_name (質問で取得 or 自動推定)

**処理**:
1. プロジェクト名を決定
2. 要望を要約し、不足項目を質問
3. Reference Links を収集（WebSearch/WebFetch）
4. `output/<project-name>/context/` フォルダを作成
5. 3ファイルを生成
6. ユーザーに確認を依頼

### 6.2 S2_BuildClaudeSystem
**目的**: 3ファイルに基づいて `.claude` 一式を構築する

**入力**:
- project_name (必須)

**処理**:
1. `output/<project-name>/context/requirements.md` を読み込み
2. ユーザー確認（未確認の場合）
3. `.claude/` 構造を生成
4. `CLAUDE.md` を生成
5. `README.md` を生成
6. 結果を報告

---

## 7. 設計原則（Non-negotiables）

### 7.1 SSOT 優先
- `context/requirements.md` が各プロジェクトのSSOT
- 他のドキュメントと矛盾がある場合、SSOTを優先

### 7.2 日本語統一
- すべての出力は日本語で統一する
- 技術用語は一般的なカタカナ表記を使用

### 7.3 ユーザー確認必須
- 3ファイル生成後、ユーザー確認なしで `.claude` を生成しない
- 確認フローを必ず挟む

### 7.4 公式ドキュメント優先
- 参照リンクは公式を優先
- 必要に応じて WebSearch/WebFetch を使用

### 7.5 独立性
- 各プロジェクトは `output/<project-name>/` で完結
- 別のプロジェクトにコピーして即座に使用可能

---

## 8. 質問カテゴリ（不足時に聞くべき内容）

### 8.1 プロジェクト基本情報
- プロジェクト名（識別子として使用）
- 目的（何を実現したいか）
- 対象ユーザー（誰が使うか）

### 8.2 機能要件
- 主要フロー（ユーザーが行う操作の流れ）
- 必須コマンド（/command 形式）
- 必須スキル（専門知識・ガイドライン）

### 8.3 Claude Code 構成要素（使い分けを質問）

**CLAUDE.md vs Rules**:
- プロジェクト全体のルールは1ページ以内に収まりますか？
  - YES → CLAUDE.md
  - NO → Rules（カテゴリ別に分割）

**Commands vs Skills**:
- ユーザーが明示的に呼び出す操作ですか？
  - YES → Commands
  - NO → Skills（オンデマンド読み込み）

**Skills の判断**:
- 時々しか使わないドメイン知識やワークフローはありますか？
- 頻繁に変更される情報を扱いますか？
- コンテキストを圧縮したいですか？
  → YES なら Skills

**Hooks の判断**:
- 必ず実行すべき処理（例外なし）はありますか？
- 編集後に自動でリントを実行したいですか？
- 保護されたフォルダへの書き込みを制御したいですか？
  → YES なら Hooks

**Sub-agents の判断**:
- 大規模なコードベース調査が必要ですか？
- 多数のファイルを読む必要がありますか？
- メインコンテキストを汚したくないですか？
  → YES なら Sub-agents

**MCP の判断**:
- 外部サービス連携が必要ですか？
  - GitHub イシュー・PR管理
  - データベースアクセス
  - Figma, Slack等のAPI連携
  → YES なら MCP

**Plugins の判断**:
- 複数プロジェクトで再利用しますか？
- チーム・コミュニティと共有しますか？
- バージョン管理が必要ですか？
  → YES なら Plugins 形式で出力

### 8.4 制約・ルール
- 禁止事項
- 必須ルール
- 品質基準

### 8.5 外部連携
- 外部システム（API、DB、ツール等）
- 参照すべきドキュメント

---

## 9. 利用フロー

### 9.1 ユーザーがやること
1. `/spec-generate [要望]` を実行
2. Claude からの質問に回答
3. 生成された3ファイルを確認
4. `/spec-build-claude` を実行
5. 生成された `.claude` 一式を対象プロジェクトにコピー

### 9.2 Claude Code がやること
1. 要望を解析し、不足項目を質問
2. 参照リンクを収集
3. `output/<project-name>/context/` に3ファイルを生成
4. ユーザー確認後、`.claude` 一式を生成
5. 結果を報告

---

## 10. 解釈優先順位

1. `docs/requirements.md`（このファイル = SSOT）
2. `docs/IMPLEMENTATION_INSTRUCTION.md`
3. `docs/REFERENCE_LINKS.md`
4. `.claude/rules/*.md`
5. その他のドキュメント

---

## 11. 完了条件

- [ ] `/spec-generate` で3ファイルが `output/<project-name>/context/` に生成される
- [ ] `/spec-build-claude` で `.claude` 一式が生成される
- [ ] 各プロジェクトが独立して利用可能
- [ ] すべての成果物が日本語で統一されている
