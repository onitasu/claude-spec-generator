# ClaudeKit Builder - Reference Links

このファイルは **ClaudeKit Builder** の実装時に参照すべき公式ドキュメント集です。

---

## 1. Claude Code 公式ドキュメント（必須）

### 1.1 基本ドキュメント

| リンク | 説明 |
|--------|------|
| https://docs.anthropic.com/en/docs/claude-code/overview | Claude Code 概要 |
| https://docs.anthropic.com/en/docs/claude-code/memory | Memory / CLAUDE.md の使い方 |
| https://docs.anthropic.com/en/docs/claude-code/agentic-coding | エージェントコーディングと Plan Mode |

### 1.2 拡張機能

| リンク | 説明 |
|--------|------|
| https://code.claude.com/docs/en/slash-commands | カスタムスラッシュコマンドの定義方法 |
| https://code.claude.com/docs/en/skills | Agent Skills の作成と設定 |
| https://code.claude.com/docs/en/sub-agents | Subagents（Task ツール）の使い方 |
| https://code.claude.com/docs/en/hooks | Hooks（PreToolUse/PostToolUse/Stop）の設定 |
| https://code.claude.com/docs/en/plugins | Plugins の作成と配布 |
| https://code.claude.com/docs/en/tools | 利用可能なツール一覧（AskUserQuestion 含む） |

### 1.3 ベストプラクティス

| リンク | 説明 |
|--------|------|
| https://code.claude.com/docs/en/best-practices | コンテキスト管理とベストプラクティス |
| https://code.claude.com/docs/en/permissions | 権限管理とサンドボックス |
| https://code.claude.com/docs/en/context-management | コンテキスト圧縮戦略 |

### 1.4 MCP（Model Context Protocol）

| リンク | 説明 |
|--------|------|
| https://modelcontextprotocol.io/ | MCP 公式サイト |
| https://code.claude.com/docs/en/mcp | Claude Code での MCP 利用ガイド |
| https://github.com/modelcontextprotocol | MCP GitHub Organization |

### 1.5 日本語版

| リンク | 説明 |
|--------|------|
| https://code.claude.com/docs/ja/overview | 概要（日本語） |
| https://code.claude.com/docs/ja/memory | Memory（日本語） |
| https://code.claude.com/docs/ja/slash-commands | コマンド（日本語） |

---

## 2. Claude Code コミュニティ資産

### 2.1 Anthropic 公式

| リンク | 説明 |
|--------|------|
| https://github.com/anthropics/skills | **公式 Skills リポジトリ** |
| https://support.claude.com/en/articles/12512176-what-are-skills | Skills とは |
| https://support.claude.com/en/articles/12512198-creating-custom-skills | カスタムスキルの作り方 |

### 2.2 コミュニティ（参考）

| リンク | 説明 |
|--------|------|
| https://github.com/wshobson/commands | コマンドコレクション |
| https://github.com/VoltAgent/awesome-claude-code-subagents | Subagent テンプレート集 |
| https://github.com/dotclaude/marketplace | DotClaude Plugin Marketplace |

---

## 3. ユーザー提供リンク

ユーザーが提供した参照リンク：

| リンク | 説明 |
|--------|------|
| https://code.claude.com/docs/ja/overview | Claude Code 概要（日本語） |
| https://code.claude.com/docs/en/common-workflows | Common workflows |
| https://code.claude.com/docs/en/memory | Memory 管理 |
| https://code.claude.com/docs/en/slash-commands | Slash commands |
| https://code.claude.com/docs/en/skills | Agent Skills |
| https://code.claude.com/docs/en/sub-agents | Subagents |
| https://code.claude.com/docs/en/hooks | Hooks reference |

---

## 4. 優先順位

参照の優先順位：

1. **Claude Code 公式ドキュメント**（Section 1）
2. **Anthropic 公式 GitHub**（Section 2.1）
3. **コミュニティ資産**（Section 2.2）

---

## 5. 収集理由

| カテゴリ | 理由 |
|---------|------|
| Claude Code 公式 | `.claude/` 構造、CLAUDE.md、コマンド、スキル、フックの正確な仕様を把握するため |
| 公式 Skills リポジトリ | スキル定義のベストプラクティスを参照するため |
| コミュニティ資産 | 実用的なコマンド/スキルのパターンを参考にするため |

---

## 6. 更新履歴

| 日付 | 内容 |
|------|------|
| 2026-01-16 | ClaudeKit Builder 用に再構成 |
| 2026-01-15 | 初版作成 |
