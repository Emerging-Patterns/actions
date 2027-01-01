# Workflow Reference

## `nix-flake-check.yml`

Runs `nix flake check` once per runner in `runners` (default JSON list: `["ubuntu-latest", "ubuntu-24.04-arm"]`).

macOS checks run daily via `macos.yml` across all public Emerging-Patterns flake repositories and open/close tracking issues on failures. Trigger a manual macOS check for any repo or branch:

```sh
gh workflow run macos.yml -R Emerging-Patterns/actions -f repository=ezsys -f ref=my-branch
```

Override `runners` if a caller requires macOS on every PR:

```yaml
jobs:
  check:
    uses: Emerging-Patterns/actions/.github/workflows/nix-flake-check.yml@main
    with:
      runners: '["ubuntu-latest", "macos-15"]'
```

## `release-please.yml`

Defaults `config-file` to `.github/release-please-config.json` and `manifest-file` to `.github/release-please-manifest.json`. Leave `release-type` empty so `googleapis/release-please-action` v4 reads those files.

- **Squash-merge** release-please PRs (per org branch rulesets) so release-please tags the merged commit and creates the GitHub release automatically.
- Conventional commits: `BREAKING CHANGE` / `type!:` bumps major; `feat` bumps minor; `fix`, `perf`, `deps`, `revert` bump patch; `chore`, `docs`, `refactor`, `test`, `ci`, `build`, `style` do not trigger a release.
- Callers using `release-please.yml` should not also run `github-release.yml`.
- `ci-workflow: ci.yml` starts the caller's CI on each release branch, which GitHub doesn't do for a branch that `github.token` pushed.
- `update-app: <name>` runs an app of the caller's flake on each release branch before its CI and commits the files it changed, for example measurements in a README. The app runs in a job that can only read the repository. If it fails, CI isn't started: run the failed job again.

Example `.github/release-please-config.json`:

```json
{
  "$schema": "https://raw.githubusercontent.com/googleapis/release-please/main/schemas/config.json",
  "always-update": true,
  "packages": {
    ".": {
      "release-type": "go",
      "include-component-in-tag": false,
      "extra-files": [
        { "type": "generic", "path": "flake.nix" },
        { "type": "generic", "path": "README.md" }
      ]
    }
  }
}
```

Example `.github/release-please-manifest.json`:

```json
{
  ".": "0.1.0"
}
```

Mark version lines in generic files with `# x-release-please-version`, or wrap blocks with `<!-- x-release-please-start-version -->` / `<!-- x-release-please-end -->`. Keep IP addresses (`127.0.0.1`) and other packages' versions outside version blocks, since release-please rewrites the first `N.N.N` on every line inside a block. Set `bootstrap-sha` on adoption to avoid replaying old history.

## `publish.yml`

Runs `ez prove` and verifies a `LICENSE` file sits beside the package entry before running `ez publish` to the Bend hub.

- A package is published under a named hub release (`<name>@X.Y.Z.0`) when its `ez.toml` has `publish-as = "<name>"` in `[package]`, or the caller passes `hub-name`. With both they have to be the same. With neither it is published by hash only. A named release needs `secrets.bend-key`, the `key` of `~/.bend/bender.json` after `bend login`.
- `ez.toml` must not set `version`: the version is the release tag's.
- Link to `https://hub.bend-lang.com/name/<name>@X.Y.Z.0` instead of embedding a package's own `0x` hash in `README.md` (`bend` includes `README.md` in the content hash).
- In a repository of several packages, pass the package's `folder` (e.g. `libs/cors`) and its own tag (`cors-v1.2.0`). Publish a package that others import by hash before them: the workflow refuses one whose imports the hub doesn't have. `release-please.yml`'s `tags` output has the tags of all packages it released.
- Can be triggered manually via `workflow_dispatch` or chained after `release-please` (see [README.md](../README.md)).

## `lock-upgrade.yml`

Runs `ez lock --upgrade` (optionally scoped to `inputs.package`) and opens a PR on `chore/ez-lock-upgrade` when `ez.lock.toml` changes. Requires `contents: write` and `pull-requests: write`.

```yaml
name: lock-upgrade
on:
  workflow_dispatch:
    inputs:
      package:
        description: "Package to upgrade"
        required: false
        type: string
        default: ""
permissions:
  contents: write
  pull-requests: write
jobs:
  upgrade:
    uses: Emerging-Patterns/actions/.github/workflows/lock-upgrade.yml@main
    with:
      package: ${{ inputs.package }}
```

## `github-release.yml` and `tag.yml`

- `github-release.yml`: creates a GitHub release on `v*` tag push (for repos not using `release-please`).
- `tag.yml`: manual `workflow_dispatch` escape hatch accepting `version` (`X.Y.Z`) and `bump` (`none`, `patch`, `minor`, `major`).
