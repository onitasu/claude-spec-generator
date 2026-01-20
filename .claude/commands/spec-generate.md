---
description: Generate requirements/implementation/reference docs from a natural language request.
---

# /spec-generate

## Purpose
自然言語の要望から `output/<project-name>/context/` に3ファイルを生成する。

## Inputs
- $ARGUMENTS: 要望（任意）。無ければ質問して取得する。

## Steps
1. S1_GenerateSpecDocs を実行する。
2. ユーザーに確認を依頼し、次の操作を案内する。

## Output Structure
```
output/
└── <project-name>/
    └── context/
        ├── requirements.md     # 要件定義書（SSOT）
        ├── implementation.md   # 実装指示書
        └── references.md       # 参照リンク集
```

## Next actions
- 確認後: `/spec-build-claude <project-name>`

## Updates
- output/<project-name>/context/requirements.md
- output/<project-name>/context/implementation.md
- output/<project-name>/context/references.md
