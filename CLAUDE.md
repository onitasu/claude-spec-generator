# ClaudeKit Builder - Project Instructions

## Purpose
このリポジトリは、ユーザーの自然言語要望から Claude Code 向けの `.claude` 一式を構築するための Agent システムです。

## Non-negotiables
- `docs/requirements.md` が SSOT。
- すべて日本語で生成する。
- 3ファイル生成後、**ユーザー確認前に `.claude` を生成しない**。
- 公式ドキュメントを優先し、必要に応じて WebSearch/WebFetch を使う。
- 成果物は `output/<project-name>/` に配置する。

## Default workflow (commands)
1. 設計書生成: `/spec-generate [自然言語の要望]`
2. `.claude` 構築: `/spec-build-claude <project-name>`

## Output structure
```
output/
└── <project-name>/
    ├── .claude/              # 生成された Claude Code 設定
    ├── CLAUDE.md             # プロジェクト指示
    ├── README.md             # プロジェクト概要
    └── context/              # 背景情報・参照資料
        ├── requirements.md   # 要件定義書（SSOT）
        ├── implementation.md # 実装指示書
        └── references.md     # 参照リンク集
```

## Output expectations
- 3ファイル（context/）は目的/フロー/制約/コマンド/スキル/参照リンクを網羅する。
- `.claude` は requirements に従って生成する。
- 各プロジェクトは独立して利用可能（対象プロジェクトにコピーして即座に使用可能）。

## Claude Code 構成要素（生成対象）

| 要素 | 用途 | 生成条件 |
|------|------|---------|
| CLAUDE.md | プロジェクト設定（1ページ以内） | 必須 |
| Commands | ユーザーが `/xxx` で呼び出す操作 | 必須 |
| Rules | 詳細なルール（カテゴリ別） | 必要に応じて |
| Skills | 専門知識・ガイドライン（オンデマンド） | 必要に応じて |
| Hooks | ツール実行前後の自動処理 | 必要に応じて |
| Sub-agents | 並列実行・重いタスクの委任 | 必要に応じて |
| MCP | 外部サービス連携 | 必要に応じて |
| Plugins | 配布可能なパッケージ形式 | 再利用時 |

## 設計原則

**最重要**: コンテキストを圧縮する機能を使い、拡張しない

- CLAUDE.md は1ページ以内に収める
- 頻繁に参照されない情報は Skills に移動
- 大規模調査は Sub-agents で実行
- 自動化できる処理は Hooks で実装
- 外部サービス連携は MCP を使用
