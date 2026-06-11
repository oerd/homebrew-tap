# homebrew-tap

This is the master agent instruction file for this repository. Keep repository policy here. `AGENTS.md` exists only as a Codex compatibility shim and should contain only Codex-specific notes.

## Repository Purpose

This repository is the Homebrew tap for oerd's personal forks of CLI tools (e.g. the `bitbucket-cli`/`bkt` fork). It should track released versions of those forks only and stay aligned with each fork's release automation.

## Working Rules

- Default branch is `main`.
- Each formula points at an `oerd/*` fork's release artifacts, never the upstream project's.
- Do not hand-edit formulas to create version drift from published releases.
- Prefer updating this repo through the owning fork's release automation (GoReleaser `brews:` block targeting `oerd/homebrew-tap`).
- When editing manually, keep formula names, URLs, SHA256 values, and `version` fields consistent with the corresponding GitHub release artifacts.

## Validation

- Check `Formula/*.rb` for version and SHA consistency.
- Keep commits focused; formula-only changes should not include unrelated repository edits.
