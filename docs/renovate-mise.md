---
title: Synchronizing mise versions
tags:
  - dot-github
  - guide
---

# Synchronizing mise versions

## How it works

mise refuses to run when the installed mise binary is older than `min_version` in `mise.toml`.
The [shared Renovate preset](../renovate-config.json) therefore updates every tracked mise
version of a repository in one pull request, grouped as `mise`:

| File | What Renovate detects |
| --- | --- |
| `mise.toml`, `.mise.toml` | `min_version` |
| `ci/cue/**/*.cue` | Calendar versions passed to `#MiseInstall` or directly to mise-action, and the constants `_mise`, `_miseVersion` and `#DefaultMiseVersion` |
| `steps/mise.cue` | The default mise version in pyrlyn/ci (`#DefaultMiseVersion`) |
| `.github/workflows/`, `.github/actions/` | The `version` input of `jdx/mise-action` |

The regex custom managers use the same dependency, `jdx/mise`, from GitHub releases. The
`mise` package rule puts all of these updates into the same pull request, so `min_version` and
the version installed in CI rise together. The seven-day minimum release age still applies.
Updating the `jdx/mise-action` action itself remains a separate update.

Renovate edits the detected values directly; it does not run CUE. Updating the generated YAML
through a separate regex keeps it consistent with CUE in the normal case.

## Enable

Extend the shared preset from the repository's `renovate.json`, as described in
[Renovate](renovate.md). No other configuration is needed. Keep each mise version in one of the
supported forms above.

## Disable

Add this package rule to the repository's own `renovate.json` to stop all mise version updates
in that repository:

```json
{
  "packageRules": [
    {
      "matchDepNames": ["jdx/mise", "github:jdx/mise", "aqua:jdx/mise", "mise"],
      "enabled": false
    }
  ]
}
```

Do not disable only some of these updates: raising `min_version` without raising the version
installed in CI breaks CI.

## Test

Validate the preset in this repository (install Renovate with mise if it is not available):

```sh
mise exec npm:renovate@latest -- renovate-config-validator --strict renovate-config.json
```

To see what Renovate detects without changing a consuming repository, run the following from
the root of that repository. To test an unmerged change, first temporarily copy the proposed
`customManagers` and `packageRules` into the consumer's `renovate.json`, appended to its existing
entries:

```sh
LOG_LEVEL=debug renovate --platform=local --dry-run=extract
```

Check that each mise entry above appears with `depName` set to `jdx/mise`, then discard the
temporary changes.

In a Renovate pull request, compare the versions in `mise.toml`, `ci/cue/` and
`.github/workflows/`, then regenerate and check the workflows in the consuming repository:

```sh
bash ci/cue/gen.sh
bash ci/cue/gen.sh check
```

In pyrlyn/ci itself, use `bash scripts/cue-gen.sh` instead. Commit any regenerated difference to
the Renovate branch before merging.

## Limitations

- Hosted Renovate cannot run the CUE generator. Deriving the YAML solely from CUE remains a
  follow-up; until then, the workflow regex updates YAML independently and the repository's CI
  checks that generated files are current.
- Only the CUE and YAML forms listed above are recognized. The version must follow the mise
  action reference, workflow syntax must be block-style, and CUE inputs before `version` must be
  scalar values. Comment lines inside a nested CUE `with` block are not skipped.
- CUE outside `ci/cue/` and `steps/mise.cue`, such as pyrlyn/infra's `ci/github/` and
  `ci/circleci/`, is not tracked.
- Prefixed versions such as `"v2026.12.1"`, the `latest` alias, and expression values are left
  unchanged. Checksum-verified downloads, such as pyrlyn/pixel-diff, use prefixed versions and
  still need a manual update of both the version and its checksums.
- Documentation that mentions a mise version is not updated.
- Some generated workflows also repeat the version in a step name, such as
  `Install mise <version> and ...` in pyrlyn/cargo-slim. Regenerate those workflows on the
  Renovate branch.
- A caller that relies on the default of an older pinned pyrlyn/ci revision still needs to
  update that revision; see [CI and pyrlyn/ci](ci-and-infra.md).
- Repository-specific package rules can override the shared grouping.

