---
name: S1_GenerateSpecDocs
description: Interview the user, collect official references, and generate requirements/implementation/reference docs.
allowed-tools:
  - AskUserQuestion
  - Read
  - Write
  - Edit
  - WebSearch
  - WebFetch
  - Grep
  - Glob
  - Bash
---

# S1_GenerateSpecDocs

## Goal
- 自然言語要望から不足情報を補完し、`output/<project-name>/context/` に3ファイルを日本語で生成する。

## Inputs
- user_request (freeform)

## Steps

### 1. プロジェクト名の決定
- 要望からプロジェクト名を推定する
- 不明確な場合は AskUserQuestion で質問する
- 識別子として使用可能な形式（英数字、ハイフン）にする

### 2. 要望のヒアリング
要望を要約し、以下の不足項目を AskUserQuestion で質問する：

**基本情報**:
- 目的/対象ユーザー/主要フロー

**CLAUDE.md vs Rules の判断**:
- プロジェクト全体のルールは1ページ以内に収まるか？
  - YES → CLAUDE.md のみ
  - NO → CLAUDE.md（簡潔）+ Rules（詳細）

**Commands の確認**:
- ユーザーが `/xxx` で呼び出す操作は？
- それぞれのコマンドの目的は？

**Skills の判断**:
- 時々しか使わないドメイン知識やワークフローはあるか？
- 頻繁に変更される情報を扱うか？
- コンテキストを圧縮したいタスクはあるか？

**Hooks の判断**:
- 必ず実行すべき処理（例外なし）はあるか？
  - 例: 編集後の自動リント、型チェック
- 保護されたフォルダへの書き込み制御は必要か？
- ツール実行前の確認プロンプトは必要か？

**Sub-agents の判断**:
- 大規模なコードベース調査が必要か？
- 多数のファイルを読む必要があるか？
- メインコンテキストを汚したくないタスクはあるか？
- 専門的な焦点が必要なタスク（レビュー、分析等）はあるか？

**MCP の判断**:
- 外部サービス連携が必要か？
  - GitHub イシュー・PR管理
  - データベースアクセス（PostgreSQL, SQLite等）
  - Figma, Slack等のAPI連携
  - その他の外部システム

**Plugins 形式の判断**:
- 複数プロジェクトで再利用するか？
- チーム・コミュニティと共有するか？
- バージョン管理が必要か？
  - YES → Plugin 形式（`.claude-plugin/`）
  - NO → Standalone 形式（`.claude/`）

**その他**:
- 制約/禁止事項
- データモデル/状態/ID規則
- 生成物と配置ルール
- 外部システム/ドメイン
- 参考リンク（ユーザー提供）

### 3. Reference Links の収集
- Claude Code 公式リンクを必ず含める
- 外部システムの公式リンクを WebSearch/WebFetch で収集する
- Subagents が使える場合は並列で収集してよい

### 4. フォルダ作成
- `output/<project-name>/` フォルダを作成
- `output/<project-name>/context/` フォルダを作成

### 5. ファイル生成
- `output/<project-name>/context/requirements.md` を生成（SSOT宣言含む）
- `output/<project-name>/context/implementation.md` を生成（参照順・実装順・禁止事項を明記）
- `output/<project-name>/context/references.md` を生成（公式リンク＋収集理由）

### 6. ユーザー確認
- 生成結果の概要を報告する
- ユーザーに確認を依頼する
- 次のアクション（`/spec-build-claude`）を案内する

## Updates
- output/<project-name>/context/requirements.md
- output/<project-name>/context/implementation.md
- output/<project-name>/context/references.md

## Important
- **ユーザー確認なしで `.claude/` を生成しない**
- すべて日本語で出力する
- プロジェクト名を必ず決定してからファイル生成に進む

## 設計原則（Claude Code）
**最重要**: コンテキストを圧縮する機能を使い、拡張しない

- CLAUDE.md は1ページ以内に収める
- 頻繁に参照されない情報は Skills に移動
- 大規模調査は Sub-agents で実行
- 自動化できる処理は Hooks で実装
- 外部サービス連携は MCP を使用
