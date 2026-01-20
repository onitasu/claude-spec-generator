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
- 目的/対象ユーザー/主要フロー
- 必須コマンド/スキル/ツール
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
