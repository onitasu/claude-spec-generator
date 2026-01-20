# ClaudeKit Builder

自然言語の要望から **Claude Code 向けの `.claude` 一式** を構築するための Agent システムです。

## できること

1. 自然言語の要望から設計書3点セットを生成
2. 設計書に基づいて `.claude` 一式を構築
3. 対象プロジェクトにコピーして即座に利用可能

## 出力構造

```
output/
└── <project-name>/
    ├── .claude/              # 生成された Claude Code 設定
    │   ├── commands/*.md     # カスタムスラッシュコマンド
    │   ├── skills/*/SKILL.md # 専門スキル
    │   ├── rules/*.md        # 強制ルール
    │   └── settings.json     # フック設定（必要な場合のみ）
    ├── CLAUDE.md             # プロジェクト指示
    ├── README.md             # プロジェクト概要
    └── context/              # 背景情報・参照資料
        ├── requirements.md   # 要件定義書（SSOT）
        ├── implementation.md # 実装指示書
        └── references.md     # 参照リンク集
```

## 使い方

### 1) 設計書生成
```
/spec-generate [要望]
```
- 自然言語で要望を入力
- 不足情報は対話で補完
- `output/<project-name>/context/` に3ファイルを生成

### 2) `.claude` 生成（ユーザー確認後）
```
/spec-build-claude <project-name>
```
- context/requirements.md を元に `.claude` を構築
- CLAUDE.md と README.md を生成

### 3) 対象プロジェクトへコピー
生成された `output/<project-name>/` の中身を対象プロジェクトにコピーして使用します。

```bash
# 例: my-app プロジェクトに適用
cp -r output/my-project/.claude /path/to/my-app/
cp output/my-project/CLAUDE.md /path/to/my-app/
```

## 参照
- `docs/requirements.md` が SSOT です
- 公式ドキュメントは `docs/REFERENCE_LINKS.md` に集約しています
