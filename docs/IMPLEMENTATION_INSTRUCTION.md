# ClaudeKit Builder - Implementation Instruction

## あなたの役割

あなた（Claude Code）は、**ClaudeKit Builder** を実行する。
目的は、ユーザーの自然言語要望から `.claude` 一式を生成し、独立したプロジェクトとして利用可能な状態にすること。

---

## 参照順（必須）

1. `docs/requirements.md`（SSOT）
2. `docs/REFERENCE_LINKS.md`
3. `.claude/rules/*.md`

**要件に反する実装は禁止。**

---

## 出力先

すべての成果物は `output/<project-name>/` に配置する。

```
output/
└── <project-name>/
    ├── .claude/
    │   ├── commands/*.md
    │   ├── skills/*/SKILL.md
    │   ├── rules/*.md
    │   └── settings.json（必要な場合のみ）
    ├── CLAUDE.md
    ├── README.md
    └── context/
        ├── requirements.md
        ├── implementation.md
        └── references.md
```

---

## 実装フェーズ

### Phase 1: 設計書生成（/spec-generate）

#### 1.1 プロジェクト名の決定
- ユーザーに質問して取得、または要望から自動推定
- 識別子として使用可能な形式（英数字、ハイフン）

#### 1.2 要望のヒアリング
以下の項目を質問で補完：
- 目的/対象ユーザー/主要フロー
- 必須コマンド/スキル/ツール
- 制約/禁止事項
- データモデル/状態/ID規則
- 生成物と配置ルール
- 外部システム/ドメイン
- 参考リンク（ユーザー提供）

#### 1.3 Reference Links の収集
- Claude Code 公式リンクを必ず含める
- 外部システムの公式リンクを WebSearch/WebFetch で収集
- Subagents が使える場合は並列で収集

#### 1.4 ファイル生成
1. `output/<project-name>/context/` フォルダを作成
2. `requirements.md` を生成（SSOT宣言含む）
3. `implementation.md` を生成（参照順・実装順・禁止事項を明記）
4. `references.md` を生成（公式リンク＋収集理由）

#### 1.5 ユーザー確認
- 生成結果の概要を報告
- ユーザーに確認を依頼
- **確認なしで Phase 2 に進まない**

### Phase 2: .claude 構築（/spec-build-claude）

#### 2.1 前提確認
- `output/<project-name>/context/requirements.md` が存在すること
- ユーザー確認が取れていること

#### 2.2 .claude/ 構造の生成
要件に基づいて以下を生成：

```
.claude/
├── commands/*.md       # 要件で定義されたコマンド
├── skills/*/SKILL.md   # 要件で定義されたスキル
├── rules/*.md          # 文体/運用ルール
└── settings.json       # フック設定（必要な場合のみ）
```

#### 2.3 CLAUDE.md の生成
- 目的/非交渉事項/主要コマンドを記載
- context/ を一次情報として参照する旨を明記

#### 2.4 README.md の生成
- プロジェクト概要
- セットアップ手順（対象プロジェクトへのコピー方法）
- 主要コマンドの使い方

---

## 品質基準

### ドキュメント品質
- 日本語で統一
- 章立てと箇条書きを明確に
- 「何を・なぜ・どうするか」が分かる粒度

### コマンド/スキル品質
- 目的が明確
- 入出力が定義されている
- 手順が具体的

---

## 禁止事項

1. **ユーザー確認なしでの `.claude/` 生成**
2. **公式ドキュメントを無視した仕様策定**
3. **SSOT との矛盾**
4. **要件にない機能の追加**
5. **出力先を `output/<project-name>/` 以外にする**

---

## チェックリスト

### Phase 1 完成時
- [ ] プロジェクト名が決定している
- [ ] `output/<project-name>/context/` が存在する
- [ ] 3ファイルが生成されている
- [ ] ユーザーに確認を依頼している

### Phase 2 完成時
- [ ] `.claude/` 構造が生成されている
- [ ] `CLAUDE.md` が生成されている
- [ ] `README.md` が生成されている
- [ ] 対象プロジェクトにコピーして即座に使用可能

---

## トラブルシューティング

### 要望が不明確な場合
→ AskUserQuestion で具体的に質問

### 外部システムの情報が不足している場合
→ WebSearch/WebFetch で公式ドキュメントを収集

### プロジェクト名が決まらない場合
→ 要望のキーワードから推定し、ユーザーに確認

---

## 完了条件

このドキュメントの実装が完了した時点で：

1. `/spec-generate` で3ファイルが生成可能
2. `/spec-build-claude` で `.claude` 一式が生成可能
3. 各プロジェクトが独立して利用可能
4. すべての成果物が日本語で統一されている
