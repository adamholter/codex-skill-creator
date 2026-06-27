## 2026-06-27

- Packaged the live local `skill-creator` Codex skill into a standalone public repo.
- Added a public README, dependency file, preview asset, and security notes.
- Fixed the scaffold template so the placeholder `description` is emitted as a valid YAML string.
- Re-ran the scaffold -> validate -> `openai.yaml` generation smoke path on a temporary skill directory.

## 2026-06-26

- Refined the live local skill guidance around `agents/openai.yaml` metadata and deterministic interface generation.
- Kept the bundled scripts focused on the three high-leverage steps: initialize, validate, and generate metadata.
