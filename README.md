![actions](https://raw.githubusercontent.com/Emerging-Patterns/.github/main/assets/banners/actions.png)

# actions

Reusable GitHub Actions workflows for Emerging-Patterns [Bend 2](https://github.com/bendlang/bend) repositories: CI checks, automated releases, Bend hub publishing, and lockfile upgrades.

See [docs/workflows.md](docs/workflows.md) for all available workflows, inputs, and configuration.

## Install

Call a workflow directly via `uses:` in your repository's `.github/workflows/*.yml`, pinned to a release tag, commit SHA, or `@main`:

```yaml
uses: Emerging-Patterns/actions/.github/workflows/<workflow>.yml@<tag-or-sha>
```

## Usage

```yaml
name: ci

on:
  pull_request:
  push:

jobs:
  check:
    uses: Emerging-Patterns/actions/.github/workflows/nix-flake-check.yml@main
```
