# questkeep/workflows

Reusable GitHub Actions workflows shared by the Questkeep repositories.

## update-toolchain

Opens (or updates) a weekly pull request that bumps the exact versions pinned in the calling
repository's `mise.toml`. Dependabot cannot do this: it has no mise ecosystem.

For every tool you list, the workflow takes the newest stable release that is at least
`minimum-release-age` old (default `2d`, the same minimum age Questkeep uses for npm and Cargo
dependencies) and writes it into `mise.toml`, plain (`node = "26.13.1"`) or in table form
(`rust = { version = "1.100.0", ... }`). Versions only ever go up.

### Use it

`.github/workflows/update-toolchain.yml` in the calling repository:

```yaml
name: Update toolchain

on:
  schedule:
    - cron: "0 13 * * 5" # Fridays, 13:00 UTC
  workflow_dispatch:

permissions:
  contents: read

jobs:
  upgrade:
    uses: questkeep/workflows/.github/workflows/update-toolchain.yml@main
    secrets: inherit
    with:
      tools: '{"node": "lts", "pnpm": "latest", "rust": "stable"}'
```

### Inputs

| Input | Default | Meaning |
|---|---|---|
| `tools` | required | JSON object: tool name from `mise.toml` to a version label (below) |
| `minimum-release-age` | `2d` | Ignore releases younger than this (a mise duration such as `2d`, `1w`) |
| `branch` | `chore/mise-upgrade` | Branch of the pull request |
| `commit-message` | `build(deps): update mise tools` | Commit message and pull request title |

Version labels:

| Label | Picks |
|---|---|
| `latest` or `stable` | the newest stable release (`stable` reads better for Rust) |
| `lts` | the newest release of the current LTS line (mise's `<tool>@lts` request), for tools that have one such as `node`; never an odd-numbered Current release |
| a prefix such as `26` or `1.100` | the newest release below that prefix |

Tool names are the plain names used in `mise.toml` (`node`, `pnpm`, `rust`).

### Rules

- **Every tool pinned in `mise.toml` must be listed in `tools`**, or the run fails: a tool you add
  to `mise.toml` would otherwise never be updated. When you add or remove a tool, update `tools`
  in the calling workflow.
- A tool listed in `tools` but not pinned in `mise.toml` is skipped with a notice (so a template
  can list tools that only some generated repositories use).
- Pin tools exactly (`node = "26.13.1"`). Pins like `"26"` or `"latest"` are rewritten to the
  newest matching version as well, but then the file no longer says what is installed.

### The pull request

The branch is rebuilt from the default branch and force-pushed on every run, so an existing
branch and pull request are updated in place (commits, title and description); if everything is
current by then, an open pull request is closed and its branch deleted. Do not add commits to the
branch.

The pull request is opened by a GitHub App, not by `GITHUB_TOKEN`, so the setting **Allow GitHub
Actions to create and approve pull requests** is not needed and CI starts as for any other pull
request. The workflow reads the organization variable `TOOLCHAIN_UPDATE_APP_ID` and the
organization secret `TOOLCHAIN_UPDATE_APP_PRIVATE_KEY` (hence `secrets: inherit` in the caller).
Both must be available to the calling repository, and the app needs the repository permissions
**Contents** and **Pull requests** (read and write) and must be installed on it.

## plugin-release

The release of a Questkeep plugin made from
[questkeep/plugin-template](https://github.com/questkeep/plugin-template), behind the plugin's
manual **Release** button. In order:

1. **Plan:** the pending changesets in `.changeset/` give the next version and the notes (the
   plugin's `pnpm exec questkeep-changeset`, [@questkeep/changeset](https://github.com/questkeep/changeset)).
   No changesets: nothing to do.
2. **Build and pack:** writes the version into the files `.changeset/config.json` lists, runs
   `sh ./build.sh` when the repository has one (a store; the Rust toolchain comes from its
   `mise.toml`), packs the zip with the plugin's `scripts/pack.mjs` and writes the registry entry
   (`minApp` from the first line of `registry/min-app`).
3. **Commit, tag and publish** (not on dry runs, only from `main`): commits
   `chore(release): vX.Y.Z`, tags it, attests the zip (build provenance, see below) and creates the
   GitHub release with the zip; a re-run finishes a release that stopped halfway.
4. **Registry pull request** (never fails the release): adds the version and the listing
   (`registry/meta.json`, the icon) to the registry and opens a pull request described with the
   registry's own pull request template. It ticks only what it checked (the registry's
   `validate.mjs --online`, a public licensed repository matching `meta.json`, a zip built from
   the tag), drops the items that do not apply, lists the permissions from `plugin.json` and adds
   the author's reasons from `registry/permissions.md`.

The scripts for steps 2 and 4 (`plugin-release/`, tested with `node --test "plugin-release/*.test.mjs"`)
are fetched from this repository's `main` while the workflow runs, so they always match it.

### Use it

`.github/workflows/release.yml` in the plugin repository:

```yaml
name: Release

on:
  workflow_dispatch:
    inputs:
      dry_run:
        description: "Dry run: compute the version, build and pack, but commit, tag and publish nothing"
        type: boolean
        default: false

concurrency:
  group: release
  cancel-in-progress: false

permissions:
  contents: read

jobs:
  release:
    uses: questkeep/workflows/.github/workflows/plugin-release.yml@main
    permissions:
      contents: write
      id-token: write
      attestations: write
    secrets: inherit
    with:
      dry_run: ${{ inputs.dry_run }}
      app-id: ${{ vars.PLUGIN_RELEASE_APP_ID }}
```

All three permissions are required. A caller that grants fewer fails before any step runs:
GitHub refuses a called workflow that asks for more than its caller allows.

- `contents: write`: the release commit, the tag and the GitHub release.
- `id-token: write` and `attestations: write`: the build provenance attestation.

### Build provenance

Before publishing, the workflow attests the zip with
[`actions/attest-build-provenance`](https://github.com/actions/attest-build-provenance). The
attestation is a signed statement, stored by GitHub, that the zip was built by this reusable
workflow, run in the plugin's repository, from the commit the run started on. Registry reviewers
check a release with:

```
gh attestation verify <id>-<version>.zip --repo <owner>/<plugin repo> \
  --signer-workflow questkeep/workflows/.github/workflows/plugin-release.yml
```

The signer is this reusable workflow, not the plugin's `release.yml`, so `--repo` alone fails:
`--signer-workflow` (or `--signer-repo questkeep/workflows`) is required. That is the point: a
plugin author can't change the workflow that signs, only the source it builds, and that source is
public at the attested commit. The output names the commit and the run. Attestations need a public repository, or
GitHub Enterprise Cloud for a private one; registry plugins are public anyway.

### Inputs and secrets

| Name | Default | Meaning |
|---|---|---|
| `dry_run` | `false` | Plan, build and pack only; commit, tag and publish nothing |
| `app-id` | empty | GitHub App that opens the registry pull request (contents and pull requests write on the registry); the questkeep organization has one (`vars.PLUGIN_RELEASE_APP_ID`) |
| `registry-repo` | `questkeep/plugins` | The registry |
| secret `PLUGIN_RELEASE_APP_PRIVATE_KEY` | | Private key of that app |
| secret `REGISTRY_TOKEN` | | Without `app-id`: a token that may push a branch to your fork of the registry and open a pull request there |

Without an app or a token the release notes end with the entry to paste into the registry by hand.

## Changing a workflow here

Callers use `@main`, so a change applies to every repository at once on its next run. Keep inputs
backwards compatible. A job that asks for a new permission breaks every caller that doesn't grant
it, so update the callers (the plugin template and the plugin repositories) first and merge the
change here last. `plugin-release.yml` is the plugin template's former release workflow: test a
change with a dry run of a plugin (Actions > Release > dry_run) before relying on it.
