---
name: S2_BuildClaudeSystem
description: Build CLAUDE.md and .claude/ structure based on requirements after user confirmation.
allowed-tools:
  - AskUserQuestion
  - Read
  - Write
  - Edit
  - Grep
  - Glob
  - Bash
---

# S2_BuildClaudeSystem

## Goal
- `output/<project-name>/context/` の3ファイルに基づいて `.claude` 一式を生成する。

## Inputs
- project_name (必須): 対象プロジェクト名

## Steps

### 1. 前提確認
- `output/<project-name>/context/requirements.md` が存在することを確認
- 存在しない場合は `/spec-generate` の実行を案内

### 2. ユーザー確認
- ユーザー確認が取れていない場合は、生成実行の承認を取る
- 承認なしで生成を開始しない

### 3. 要件の読み込みと形式判断
- `output/<project-name>/context/requirements.md` を読み込む
- `output/<project-name>/context/implementation.md` を読み込む
- `output/<project-name>/context/references.md` を読み込む
- 出力形式を判断（Plugin 形式 or Standalone 形式）

### 4A. Standalone 形式の場合（`.claude/`）

要件に基づいて以下を生成：

#### 4A-1. Rules の生成（必須）

**配置**: `output/<project-name>/.claude/rules/[category].md`

**構造**:
```markdown
# [ルールカテゴリ名]

## 原則
[基本原則を記載]

## ルール

### 1. [ルール名]
[詳細説明]

## チェックリスト
- [ ] 項目1
- [ ] 項目2

## 例外
[例外ケースがあれば記載]
```

**生成するファイル例**:
- `editorial.md` - 文体・表記ルール
- `operations.md` - 運用ルール
- `quality.md` - 品質基準（必要に応じて）

#### 4A-2. Commands の生成（必須）

**配置**: `output/<project-name>/.claude/commands/[command-name].md`

**構造**:
```markdown
---
description: コマンドの簡潔な説明（1行）
---

# /[command-name]

## Purpose
このコマンドの目的

## Inputs
- $ARGUMENTS: 引数の説明

## Steps
1. ステップ1
2. ステップ2
3. ステップ3

## Updates
- 更新されるファイル一覧

## Important
- 重要な注意事項
```

**注意**: 要件で定義されたコマンドごとに1ファイル生成

#### 4A-3. Skills の生成（必要に応じて）

**配置**: `output/<project-name>/.claude/skills/[skill-name]/SKILL.md`

**構造**:
```markdown
---
name: skill-name
description: スキルの説明（Claudeが委譲判断に使用）
allowed-tools:
  - Read
  - Grep
  - Glob
---

# [Skill名]

## Goal
達成すべき目標

## Inputs
必要な入力

## Steps
実行手順

## Outputs
生成物

## Quality Checks
品質チェック項目
```

**注意**: frontmatter は必須

#### 4A-4. Sub-agents の生成（必要に応じて）

**配置**: `output/<project-name>/.claude/agents/[agent-name].md`

**構造**:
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

あなたは[役割]です。呼び出されたときは：

1. [ステップ1]
2. [ステップ2]
3. [ステップ3]

## 重要な原則
- 原則1
- 原則2

## チェックリスト
- [ ] 項目1
- [ ] 項目2
```

**frontmatter フィールド**:
- `name` (必須): エージェント識別子
- `description` (必須): Claudeが委譲判断に使用
- `tools`: 使用可能ツール（省略時は全ツール）
- `model`: sonnet, opus, haiku, inherit
- `permissionMode`: default, acceptEdits, dontAsk, bypassPermissions, plan
- `skills`: プリロードするSkills

#### 4A-5. settings.json の生成（Hooks/MCP が必要な場合）

**配置**: `output/<project-name>/.claude/settings.json`

**構造**:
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
            "description": "自動リント"
          }
        ]
      }
    ]
  },
  "mcpServers": {
    "server-name": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-sqlite"],
      "env": {
        "SQLITE_DB_PATH": "./db/data.sqlite"
      }
    }
  }
}
```

**Hooks タイプ**:
- `PreToolUse`: ツール実行前
- `PostToolUse`: ツール実行後
- `PrePromptSubmit`: プロンプト送信前
- `Stop`: セッション終了時

**Hook アクション**:
- `type: command`: シェルコマンド実行
- `type: confirm`: ユーザー確認
- `type: block`: 実行をブロック

**注意**: Hooks または MCP が要件にない場合は生成しない

### 4B. Plugin 形式の場合（`.claude-plugin/`）

要件に基づいて以下を生成：

#### 4B-1. plugin.json の生成（必須）

**配置**: `output/<project-name>/.claude-plugin/plugin.json`

**構造**:
```json
{
  "name": "project-name",
  "version": "1.0.0",
  "description": "プロジェクトの説明",
  "author": {
    "name": "Author Name"
  },
  "skills": ["skill1", "skill2"],
  "agents": ["agent1", "agent2"],
  "hooks": true,
  "mcp": ["server-name"]
}
```

**フィールド**:
- `name` (必須): プラグイン識別子（コマンドの名前空間）
- `version` (必須): セマンティックバージョニング
- `description` (必須): プラグインマネージャーに表示
- `author`: 帰属表示用
- `skills`: 含まれるSkillsのリスト
- `agents`: 含まれるSub-agentsのリスト
- `hooks`: Hooksが含まれるか（boolean）
- `mcp`: MCPサーバーのリスト

#### 4B-2. Commands の生成（必須）

**配置**: `output/<project-name>/commands/[command-name].md`

**構造**: Standalone形式と同じ（frontmatterを含む）

**注意**:
- `.claude-plugin/` の外部に配置
- 呼び出し時は `/plugin-name:command-name` 形式

#### 4B-3. Rules の生成

**配置**: `output/<project-name>/rules/[category].md`

**構造**: Standalone形式と同じ

**注意**: `.claude-plugin/` の外部に配置

#### 4B-4. Skills の生成（必要に応じて）

**配置**: `output/<project-name>/skills/[skill-name]/SKILL.md`

**構造**: Standalone形式と同じ（frontmatterを含む）

**注意**: `.claude-plugin/` の外部に配置

#### 4B-5. Sub-agents の生成（必要に応じて）

**配置**: `output/<project-name>/agents/[agent-name].md`

**構造**: Standalone形式と同じ（frontmatterを含む）

**注意**: `.claude-plugin/` の外部に配置

#### 4B-6. hooks.json の生成（Hooks が必要な場合）

**配置**: `output/<project-name>/hooks/hooks.json`

**構造**:
```json
{
  "hooks": {
    "PreToolUse": [...],
    "PostToolUse": [...],
    "PrePromptSubmit": [...]
  }
}
```

**注意**:
- Plugin形式では `settings.json` ではなく `hooks/hooks.json`
- `.claude-plugin/` の外部に配置

#### 4B-7. .mcp.json の生成（MCP が必要な場合）

**配置**: `output/<project-name>/.mcp.json`

**構造**:
```json
{
  "mcpServers": {
    "server-name": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-sqlite"],
      "env": {
        "SQLITE_DB_PATH": "./db/data.sqlite"
      }
    }
  }
}
```

**注意**:
- Plugin形式では独立したファイル
- `.claude-plugin/` の外部に配置

### 5. CLAUDE.md の生成
- `output/<project-name>/CLAUDE.md` を生成
- **重要**: 1ページ以内に収める（コンテキスト圧縮）
- 目的/非交渉事項/主要コマンドを記載
- `context/` を一次情報として参照する旨を明記
- Sub-agents の使用方法を記載（Task ツールで起動）
- 設定の優先度を明記（CLAUDE.local.md > CLAUDE.md）

### 6. README.md の生成
- `output/<project-name>/README.md` を生成
- プロジェクト概要
- セットアップ手順（対象プロジェクトへのコピー方法）
- 主要コマンドの使い方

### 7. 報告
- 生成結果を短く報告する
- 生成されたファイル一覧を表示する

## Updates
- output/<project-name>/CLAUDE.md
- output/<project-name>/README.md
- output/<project-name>/.claude/rules/*.md（必須）
- output/<project-name>/.claude/commands/*.md（必須）
- output/<project-name>/.claude/skills/*/SKILL.md（必要に応じて）
- output/<project-name>/.claude/settings.json（Hooks/MCP が必要な場合）

## Important
- **ユーザー確認が取れてから生成を開始する**
- すべて日本語で出力する
- 要件に定義されていない機能は生成しない

## 設計原則（Claude Code）
**最重要**: コンテキストを圧縮する機能を使い、拡張しない

- CLAUDE.md は1ページ以内に収める
- 頻繁に参照されない情報は Skills に移動
- 大規模調査は Sub-agents で実行（`.claude/agents/*.md`）
- 自動化できる処理は Hooks で実装（`settings.json`）
- 外部サービス連携は MCP を使用（`settings.json`）

## 出力形式の判断
- **Plugin形式**: 複数プロジェクトで再利用、バージョン管理が必要
  - `.claude-plugin/plugin.json` を生成
  - commands/, skills/等は外部に配置
- **Standalone形式**: 単一プロジェクト専用、短いコマンド名
  - `.claude/` 以下に配置
  - `/command` 形式（名前空間なし）
