# Codex Skill Creator

Build cleaner Codex skills with a starter template, quick validator, and deterministic `agents/openai.yaml` generator.

![Preview](assets/preview.svg)

`codex-skill-creator` is a small, portable extraction of Adam Holter's live local skill for creating and tightening Codex skills. It helps with the boring parts that otherwise get rewritten every time:

- scaffold a new skill folder
- normalize the skill name
- generate `agents/openai.yaml` deterministically
- validate frontmatter before you ship
- keep supporting references close to the skill

## Why It Is Useful

Most skill-writing advice is either too vague to reuse or too tied to one person's private setup. This repo keeps the useful parts:

- a concise `SKILL.md` guide for how to design skills
- a reusable initializer for new skill folders
- a small validator for the required frontmatter rules
- a helper for generating UI-facing `agents/openai.yaml`

## What Is Included

- `SKILL.md`: the actual Codex skill for creating or updating skills
- `scripts/init_skill.py`: scaffold a new skill with optional resource folders
- `scripts/quick_validate.py`: validate a skill's frontmatter and naming rules
- `scripts/generate_openai_yaml.py`: generate `agents/openai.yaml` from a skill
- `references/openai_yaml.md`: constraints and examples for `agents/openai.yaml`
- `agents/openai.yaml`: the UI metadata for this skill itself

## Quick Start

Install the one dependency:

```bash
python3 -m pip install -r requirements.txt
```

Create a new skill:

```bash
python3 scripts/init_skill.py my-new-skill --path ./sandbox
```

Create a skill with scripts and references:

```bash
python3 scripts/init_skill.py browser-audit --path ./sandbox --resources scripts,references
```

Validate a skill:

```bash
python3 scripts/quick_validate.py ./sandbox/my-new-skill
```

Generate UI metadata:

```bash
python3 scripts/generate_openai_yaml.py ./sandbox/my-new-skill
```

Override interface fields deterministically:

```bash
python3 scripts/generate_openai_yaml.py \
  ./sandbox/my-new-skill \
  --interface 'display_name=My New Skill' \
  --interface 'short_description=Help with My New Skill tasks'
```

## Smoke-Tested Commands

These commands were re-run for the public package on `2026-06-27`:

```bash
tmpdir="$(mktemp -d)"
python3 scripts/init_skill.py "My New Skill" --path "$tmpdir" --resources scripts,references --examples
python3 scripts/quick_validate.py "$tmpdir/my-new-skill"
python3 scripts/generate_openai_yaml.py "$tmpdir/my-new-skill"
```

Expected outcome:

- `init_skill.py` creates `my-new-skill/`
- `quick_validate.py` prints `Skill is valid!`
- `generate_openai_yaml.py` writes `agents/openai.yaml`

## Repo Layout

```text
codex-skill-creator/
├── SKILL.md
├── agents/openai.yaml
├── references/openai_yaml.md
├── scripts/
│   ├── generate_openai_yaml.py
│   ├── init_skill.py
│   └── quick_validate.py
└── assets/
    ├── preview.svg
    ├── skill-creator-small.svg
    └── skill-creator.png
```

## Security And Portability

- no personal machine paths
- no tokens, cookies, or private notes
- no account-specific configuration
- no browser profiles or synced private data

The repo is intentionally small so it can be copied into another skill collection or adapted into a different agent setup.
