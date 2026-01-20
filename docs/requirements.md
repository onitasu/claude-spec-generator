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

## 3. コマンド要件

### 3.1 メインコマンド
| コマンド | 説明 |
|---------|------|
| `/spec-generate [要望]` | 自然言語要望から3ファイルを生成する |
| `/spec-build-claude` | 3ファイルに基づいて `.claude` 一式を構築する |

### 3.2 コマンドフロー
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

## 4. 生成ファイル仕様

### 4.1 requirements.md（要件定義書）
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

### 4.2 implementation.md（実装指示書）
**配置**: `output/<project-name>/context/implementation.md`

**必須項目**:
- 参照順位（SSOTが最優先であることを明記）
- 実装順序
- 禁止事項
- 品質基準

### 4.3 references.md（参照リンク集）
**配置**: `output/<project-name>/context/references.md`

**必須項目**:
- Claude Code 公式ドキュメント（必須）
- 外部システムの公式ドキュメント（該当する場合）
- 各リンクの収集理由

---

## 5. スキル要件

### 5.1 S1_GenerateSpecDocs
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

### 5.2 S2_BuildClaudeSystem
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

## 6. 設計原則（Non-negotiables）

### 6.1 SSOT 優先
- `context/requirements.md` が各プロジェクトのSSOT
- 他のドキュメントと矛盾がある場合、SSOTを優先

### 6.2 日本語統一
- すべての出力は日本語で統一する
- 技術用語は一般的なカタカナ表記を使用

### 6.3 ユーザー確認必須
- 3ファイル生成後、ユーザー確認なしで `.claude` を生成しない
- 確認フローを必ず挟む

### 6.4 公式ドキュメント優先
- 参照リンクは公式を優先
- 必要に応じて WebSearch/WebFetch を使用

### 6.5 独立性
- 各プロジェクトは `output/<project-name>/` で完結
- 別のプロジェクトにコピーして即座に使用可能

---

## 7. 質問カテゴリ（不足時に聞くべき内容）

### 7.1 プロジェクト基本情報
- プロジェクト名（識別子として使用）
- 目的（何を実現したいか）
- 対象ユーザー（誰が使うか）

### 7.2 機能要件
- 主要フロー（ユーザーが行う操作の流れ）
- 必須コマンド（/command 形式）
- 必須スキル（自動実行される処理）

### 7.3 制約・ルール
- 禁止事項
- 必須ルール
- 品質基準

### 7.4 外部連携
- 外部システム（API、DB、ツール等）
- 参照すべきドキュメント

---

## 8. 利用フロー

### 8.1 ユーザーがやること
1. `/spec-generate [要望]` を実行
2. Claude からの質問に回答
3. 生成された3ファイルを確認
4. `/spec-build-claude` を実行
5. 生成された `.claude` 一式を対象プロジェクトにコピー

### 8.2 Claude Code がやること
1. 要望を解析し、不足項目を質問
2. 参照リンクを収集
3. `output/<project-name>/context/` に3ファイルを生成
4. ユーザー確認後、`.claude` 一式を生成
5. 結果を報告

---

## 9. 解釈優先順位

1. `docs/requirements.md`（このファイル = SSOT）
2. `docs/IMPLEMENTATION_INSTRUCTION.md`
3. `docs/REFERENCE_LINKS.md`
4. `.claude/rules/*.md`
5. その他のドキュメント

---

## 10. 完了条件

- [ ] `/spec-generate` で3ファイルが `output/<project-name>/context/` に生成される
- [ ] `/spec-build-claude` で `.claude` 一式が生成される
- [ ] 各プロジェクトが独立して利用可能
- [ ] すべての成果物が日本語で統一されている
