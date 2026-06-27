# Security Review

This repo is a cleaned public extraction of a local Codex skill.

Review performed on `2026-06-27`:

- searched for secrets, tokens, cookies, and private machine paths
- confirmed there are no browser profiles, session exports, or personal notes
- kept only the files needed to understand and reuse the skill
- replaced the original local-only license filename with `LICENSE`

Remaining assumptions:

- the scripts require `PyYAML`
- the skill content references Codex and `agents/openai.yaml`, which are intentional product concepts rather than private internal data
