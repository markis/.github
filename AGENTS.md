# AGENTS.md - Developer Guide for AI Coding Assistants

This guide is for AI coding assistants working on markis/.github.

## Project Overview

Shared GitHub building blocks for the markis repositories: the reusable
`hk-check.yml` workflow that runs a repo's hk steps with its mise-pinned tools,
plus the default `SECURITY.md`.

## Layout

- `.github/workflows/hk-check.yml` - reusable workflow callers pin by commit
  SHA.
- `.github/workflows/ci.yml` - checks for this repository.
- `SECURITY.md` - default security policy for every markis repository.

## Build, Test, and Lint Commands

```bash
mise install          # tools pinned in .config/mise.toml
hk check --all        # every check CI runs
hk fix --all          # apply automatic fixes where a step supports them
```

The checks in `.config/hk.pkl` are: `actionlint`. The pre-commit hook runs the
linters without changing files.

## Notes

Changing `hk-check.yml` inputs affects every caller: add inputs rather than
rename them, tag a release, and let Renovate bump the callers' pins.

## Git Workflow

- Main branch: `main`, protected by a ruleset; changes land through
  squash-merged pull requests.
- Commit messages and pull request titles follow Conventional Commits (`feat:`,
  `fix:`, `chore:`, `ci:`, `docs:`).
- CI (`.github/workflows/ci.yml`) runs these hk steps through the local
  `hk-check.yml`, the same workflow every caller uses.
- Renovate (`.github/renovate.json5`, shared presets from
  markis/renovate-config) opens dependency and tool-version updates.
