---
description: Build CLAUDE.md and .claude/ based on the generated requirements.
---

# /spec-build-claude

## Purpose
`output/<project-name>/context/` の3ファイルに基づいて `.claude` 一式を生成する。

## Inputs
- $ARGUMENTS: プロジェクト名（必須）。output/ 内のフォルダ名を指定する。

## Steps
1. プロジェクト名が指定されていない場合は、output/ 内のフォルダ一覧を表示して選択を促す。
2. S2_BuildClaudeSystem を実行する。
3. 生成内容を短く報告する。

## Output Structure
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

## Usage
```
/spec-build-claude my-project
```

## Updates
- output/<project-name>/CLAUDE.md
- output/<project-name>/README.md
- output/<project-name>/.claude/rules/*.md
- output/<project-name>/.claude/commands/*.md
- output/<project-name>/.claude/skills/*/SKILL.md
- output/<project-name>/.claude/settings.json (if required)
