# actions

## Install

Call a workflow from this repository with `uses:`. Pin the ref to a release tag or commit SHA.

```yaml
jobs:
  check:
    uses: Emerging-Patterns/actions/.github/workflows/nix-flake-check.yml@<tag-or-sha>
  release:
    permissions:
      contents: write
    uses: Emerging-Patterns/actions/.github/workflows/github-release.yml@<tag-or-sha>
  tag:
    permissions:
      contents: write
    uses: Emerging-Patterns/actions/.github/workflows/tag.yml@<tag-or-sha>
    with:
      version: ${{ inputs.version }}
      bump: ${{ inputs.bump }}
  publish:
    uses: Emerging-Patterns/actions/.github/workflows/publish.yml@<tag-or-sha>
    with:
      tag: ${{ inputs.tag }}
      hub-name: my-package        # optional: publish as my-package@X.Y.Z.0
    secrets:
      bend-key: ${{ secrets.BEND_HUB_KEY }}   # needed with hub-name
  lock-upgrade:
    permissions:
      contents: write
      pull-requests: write
    uses: Emerging-Patterns/actions/.github/workflows/lock-upgrade.yml@<tag-or-sha>
    with:
      package: ${{ inputs.package }}
  release-please:
    permissions:
      contents: write
      pull-requests: write
      issues: write
    uses: Emerging-Patterns/actions/.github/workflows/release-please.yml@<tag-or-sha>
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

`nix flake check` runs once per runner in `runners`, a JSON list, which is
`["ubuntu-latest", "ubuntu-24.04-arm"]` unless set, and once per runner in
`optional-runners`, `["macos-15"]` unless set (`macos-14` until GitHub
retired it on 2026-11-02; `macos-15` is arm64 too). Each runner needs the
flake's `checks` for its system. The `check` job, the status branch rules
require, passes when every runner in `runners` did; it doesn't wait for
`optional-runners`, whose jobs (`flake (<runner>, optional)`) still run and
show red when they fail, so a slow macOS queue doesn't hold a merge.
The optional runners only run when the change touches `optional-paths`, a
regex over changed paths: by default C/JS effect code (`.c`, `.h`, `.js`,
`.mjs`, `.cjs`) and the files that move the toolchain or a dependency
(`flake.nix`, `flake.lock`, `ez.toml`, `ez.lock.toml`). Pure Bend behaves
the same on every system, so a change to `.bend` files alone skips macOS. A
push with no base to compare and a manual run always run them.
`optional-runners: '[]'` runs none; listing macOS in `runners` makes it
required again:

```yaml
jobs:
  check:
    uses: Emerging-Patterns/actions/.github/workflows/nix-flake-check.yml@main
    with:
      runners: '["ubuntu-latest", "macos-15"]'
      optional-runners: '[]'
```

```yaml
name: release

on:
  push:
    tags:
      - "v*"

permissions:
  contents: write

jobs:
  release:
    uses: Emerging-Patterns/actions/.github/workflows/github-release.yml@main
```

`github-release` creates a GitHub release for an existing `v*` tag. `release-please` already creates that release, so callers of `release-please` skip this workflow.

```yaml
name: release-please

on:
  push:
    branches: [main] # or master

permissions:
  contents: write
  pull-requests: write
  issues: write

jobs:
  release-please:
    uses: Emerging-Patterns/actions/.github/workflows/release-please.yml@main
```

That caller is thin: it has no `with:` block. The workflow defaults `config-file` to `.github/release-please-config.json` and `manifest-file` to `.github/release-please-manifest.json`. Pass `config-file` and `manifest-file` only when a caller overrides those paths.

**Squash-merge release-please pull requests**, as the org's main rulesets require. release-please finds the merged release pull request by its label and tags the commit it landed as, so the tag and GitHub release follow (ezhttp v0.19.0–v0.21.0 were released this way).

`release-please` is the automatic path. A push to the default branch opens or updates a release pull request from conventional commits. A breaking change (`BREAKING CHANGE` or `type!:`) bumps major, `feat` bumps minor, and other changelog commits (`fix`, `perf`, `deps`, `revert`) bump patch. `chore`, `docs`, `refactor`, `test`, `ci`, `build`, and `style` stay out of the changelog, so they do not open a release. With nothing to release, the run succeeds and does not tag. Merging the release pull request tags `vX.Y.Z` and creates the GitHub release. The release commit is a `chore`, so that merge does not open another release. release-please writes the notes from `CHANGELOG.md`. Callers should not also run `github-release.yml` on that tag.

Pin `@main` while this workflow is moving, or pin a release tag or commit SHA. `issues: write` is required so release-please can label the pull request.

Leave the `release-type` input empty and commit `.github/release-please-config.json` and `.github/release-please-manifest.json` in the caller. `googleapis/release-please-action` v4 reads extra files from that config. A non-empty `release-type` input ignores `config-file` and `manifest-file`.

`go` maintains `CHANGELOG.md` and versions `flake.nix` through `extra-files`. `simple` rewrites `version.txt`. `node` updates `package.json`, and it is what release-please uses when the config omits `release-type`. Set `include-component-in-tag` to false so the tag is `vX.Y.Z`.

`.github/release-please-config.json`:

```json
{
  "$schema": "https://raw.githubusercontent.com/googleapis/release-please/main/schemas/config.json",
  "packages": {
    ".": {
      "release-type": "go",
      "include-component-in-tag": false,
      "extra-files": [
        {
          "type": "generic",
          "path": "flake.nix"
        }
      ]
    }
  }
}
```

`.github/release-please-manifest.json`:

```json
{
  ".": "0.1.0"
}
```

The manifest entry is the version already released. Mark the version line in `flake.nix`:

```nix
version = "0.1.0"; # x-release-please-version
```

Repos with more version files put them in `extra-files`. Generic files (`version.bend`, READMEs) need `x-release-please-version` on the version line, or `x-release-please-start-version` and `x-release-please-end` around a block (in Markdown, as HTML comments). In a block release-please rewrites the first `N.N.N` of every line, so keep addresses (`127.0.0.1`) and other packages' versions outside. Set `"always-update": true` at the top of the config: without it release-please leaves an open release pull request alone until its notes change, and a line that starts naming the version meanwhile is released with the old one. A VS Code `package.json` uses the JSON updater at that repo's path:

```json
"extra-files": [
  { "type": "generic", "path": "flake.nix" },
  { "type": "generic", "path": "version.bend" },
  { "type": "json", "path": "package.json", "jsonpath": "$.version" },
  { "type": "generic", "path": "README.md" }
]
```

`config-file` and `manifest-file` override `.github/release-please-config.json` and `.github/release-please-manifest.json`. `target-branch` overrides the default branch. Set `bootstrap-sha` in the config to the adoption commit so older history does not open the first release pull request. `secrets.token` is an optional PAT; with the default `github.token`, the tag push does not start another workflow. Outputs include `tag_name` when a root release is created. Hub publish stays a separate `workflow_dispatch` of `publish.yml`.

```yaml
name: tag

on:
  workflow_dispatch:
    inputs:
      version:
        description: "X.Y.Z to tag (empty = version in flake.nix)"
        required: false
        type: string
        default: ""
      bump:
        description: "none, patch, minor, or major"
        required: false
        type: choice
        options:
          - none
          - patch
          - minor
          - major
        default: none

permissions:
  contents: write

jobs:
  tag:
    uses: Emerging-Patterns/actions/.github/workflows/tag.yml@main
    with:
      version: ${{ inputs.version }}
      bump: ${{ inputs.bump }}
```

`tag` is the manual escape hatch. Automatic releases use `release-please`.

```yaml
name: publish

on:
  workflow_dispatch:
    inputs:
      tag:
        description: "Existing tag to publish, e.g. v0.4.0"
        required: true
        type: string

jobs:
  publish:
    uses: Emerging-Patterns/actions/.github/workflows/publish.yml@main
    with:
      tag: ${{ inputs.tag }}
```

`publish` runs `ez publish` only from `workflow_dispatch`. `release-please` does not call it. The hub `0x` changes only on publish, so a tag can lead it. A README does not state its package's `0x`: since bend 2.0.40 the README is part of what is hashed. It links to `https://hub.bend-lang.com/name/<name>@X.Y.Z.0`, which answers with it.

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

`lock-upgrade` is `workflow_call` only. Callers are `workflow_dispatch`. Directors and humans trigger an ordered pass across repos, following the dependency graph. The workflow runs `ez lock --upgrade` and opens a pull request when the tree changes. `package` is forwarded as `--package` when set. `branch` defaults to `chore/ez-lock-upgrade`. An empty `title` is `Upgrade ez lock`, or `Upgrade ez lock for <package>` when `package` is set. An empty `body` is that command and the diff stat.

The workflow uses `github.token`. The caller needs `contents: write` and `pull-requests: write`. Pull request CI may stay idle under `github.token`; that is accepted. `secrets.token` is an optional escape hatch for checkout, push, and the pull request.

## Release, then publish to the Bend hub

release-please cuts the release; a second job in the same caller publishes
the new tag, so a release reaches the hub with no one running anything. The
publish job runs the package's proof gate (`ez prove`) and refuses a package
with no LICENSE beside its entry before it uploads, since an upload is
permanent. `BEND_HUB_KEY` is the `key` of a Bender login
(`~/.bend/bender.json` after `bend login`) whose account owns the hub name.

```yaml
name: release-please
on:
  push:
    branches: [main]
permissions:
  contents: write
  pull-requests: write
  issues: write
jobs:
  release-please:
    uses: Emerging-Patterns/actions/.github/workflows/release-please.yml@<sha>
  publish:
    needs: release-please
    if: needs.release-please.outputs.release_created == 'true'
    permissions:
      contents: read
    uses: Emerging-Patterns/actions/.github/workflows/publish.yml@<sha>
    with:
      tag: ${{ needs.release-please.outputs.tag_name }}
      hub-name: my-package
    secrets:
      bend-key: ${{ secrets.BEND_HUB_KEY }}
```
