# markis/.github

Shared GitHub Actions building blocks for `markis/*` repos.

## `hk-check.yml`

Runs a repo's [hk](https://hk.jdx.dev) steps in CI with the tool versions pinned in its mise config
(`.config/mise.toml` or `mise.toml`). The repo defines *what* to check in `.config/hk.pkl`; this
workflow only defines *how* CI runs it, so commits, local `hk check` and CI stay identical.

```yaml
# .github/workflows/check.yml
name: "check"
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
permissions:
  contents: read
jobs:
  check:
    uses: markis/.github/.github/workflows/hk-check.yml@<sha> # v1.0.0
    with:
      apt-packages: "libusb-1.0-0-dev librtlsdr-dev" # optional
```

| Input | Default | Purpose |
|---|---|---|
| `hk-args` | `--all --no-fail-fast` | Arguments for `hk check` |
| `apt-packages` | `""` | Ubuntu packages to install first (cgo headers) |
| `setup` | `""` | Command run via `mise exec` before `hk check` (e.g. `npm ci`, `pnpm install --frozen-lockfile`) |
| `after` | `""` | Command run via `mise exec` after `hk check`, even on failure (e.g. coverage summary) |
| `artifact-name` / `artifact-path` | `""` | Upload files produced by the run (e.g. `coverage.out`) |
| `runs-on` | `"ubuntu-latest"` | JSON runner label, e.g. `["self-hosted"]` (private repos only) |

The status check is named **`check / hk`**: require that in the repo's `main` ruleset.

Callers pin a commit SHA with a version comment; Renovate's `github-actions` manager keeps the pin
current. This repo is public because public repos can only call public reusable workflows.
