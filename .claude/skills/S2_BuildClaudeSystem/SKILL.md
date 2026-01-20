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

### 3. 要件の読み込み
- `output/<project-name>/context/requirements.md` を読み込む
- `output/<project-name>/context/implementation.md` を読み込む
- `output/<project-name>/context/references.md` を読み込む

### 4. .claude/ 構造の生成
要件に基づいて以下を生成：
- `output/<project-name>/.claude/rules/*.md` - 文体/運用ルール
- `output/<project-name>/.claude/commands/*.md` - 要件で定義されたコマンド
- `output/<project-name>/.claude/skills/*/SKILL.md` - 要件で定義されたスキル
- `output/<project-name>/.claude/settings.json` - フック設定（必要な場合のみ）

### 5. CLAUDE.md の生成
- `output/<project-name>/CLAUDE.md` を生成
- 目的/非交渉事項/主要コマンドを記載
- `context/` を一次情報として参照する旨を明記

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
- output/<project-name>/.claude/rules/*.md
- output/<project-name>/.claude/commands/*.md
- output/<project-name>/.claude/skills/*/SKILL.md
- output/<project-name>/.claude/settings.json (if required)

## Important
- **ユーザー確認が取れてから生成を開始する**
- すべて日本語で出力する
- 要件に定義されていない機能は生成しない
