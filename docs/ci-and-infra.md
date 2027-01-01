---
title: CI and pyrlyn/ci
tags:
  - dot-github
  - reference
---

# CI and pyrlyn/ci

Shared CI lives in [pyrlyn/ci](https://github.com/pyrlyn/ci). Its
[README](https://github.com/pyrlyn/ci#readme) and
[usage guide](https://github.com/pyrlyn/ci/blob/main/docs/Usage.md) are the reference for setup,
inputs, secrets and permissions; this page is the standard a repository follows when it moves its
CI there.

## What lives in pyrlyn/ci

The main part is a CUE module that a repository builds its own workflows from:

- `steps/`: the pins of all shared actions and the checkout, cache and mise steps.
- `pipeline/`: triggers, concurrency, the `/ci` comment and the result of a manual run.
- `templates/gen.sh`: the generator that a repository copies to `ci/cue/gen.sh`.

The jobs themselves (format, lint, tests, scans, release builds) are defined in each repository's
`ci/cue`. There is no shared Rust, scan or release workflow. macOS is arm64 (Apple Silicon,
`aarch64-apple-darwin`) only; Intel Macs are unsupported.

Reusable workflows (`on: workflow_call`, under `.github/workflows/`):

- `ci-command.yml` - starts a repository's CI from a `/ci` or `run ci` comment.
- `ci-report.yml` - copies the result of such a run to the commit.
- `website.yml` - builds and publishes the project repository's own static documentation site.
- `website-preview.yml` - previews that site for a pull request.
- `cloudflare-static.yml` - deploys a static site to Cloudflare.

There is one composite action, `.github/actions/stop-run`: it cancels a run from a failed job.

`ci.yml`, `ci-comment.yml` and `publish.yml` belong to pyrlyn/ci itself: its own checks, its own
`/ci` comment and the publication of the CUE module.

## Product documentation publication

The product repository is the authoritative source of its documentation. Publish it through the
project's configured website workflow and link to that documentation from pyrlyn/landing.
Keep product pages and landing-specific content in Landing; do not copy product documentation
into it.

Do not add, reactivate or use legacy documentation sync workflows that push documentation into
Landing or automatically open documentation pull requests there. Retire any remaining legacy
callers and their generated source through separate owner-reviewed changes; preserve legitimate
project website publication workflows (see [Protected files](protected-files.md)).

## What stays in each repository

- `ci/cue`: the definitions of its workflows, and the workflow YAML generated from them
  ([Generated workflows](#generated-workflows)).
- The callers of the reusable workflows above: triggers, `concurrency`, job `permissions`,
  secrets and a `uses:` of the pyrlyn/ci workflow.
- Its release workflow, where it has one ([releases](releases.md)).
- `.github/dependabot.yml`, where it has one (GitHub reads it only from the repository itself).
- The files on the [stop list](protected-files.md), which migration work does not touch.

## Generated workflows

Where a repository generates workflow YAML from CUE, the CUE definitions are the authoritative
source. Edit CUE, regenerate the checked-in YAML and run the repository's parity checks;
never edit only the generated files. Keep the actual generator, commands and paths documented
locally. A repository with no generated workflows does not need a fictional CUE entrypoint.
See the [CUE-generated CI profile](profiles/ci-cue.md).

## Pinning

Reference reusable workflows and actions by full commit SHA, with a comment naming the ref:

```yaml
uses: pyrlyn/ci/.github/workflows/website.yml@<40-char sha> # main 2026-12-31
```

Never reference `@main` or a tag. How a pin moves depends on where it is:

- In a generated workflow the action pins come from pyrlyn/ci. `ci/cue/revision` holds the commit
  in use; `bash ci/cue/gen.sh update` takes the newest one and writes the YAML again. Commit both
  in a pull request. Never edit a pin in the generated YAML.
- In a hand-written workflow [Renovate](renovate.md) moves the pin by pull request.

## Concurrency

Only the newest run of a workflow on a ref should execute. The convention:

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true # CI, lint, scans
```

- CI, lint and scan workflows cancel older runs (`cancel-in-progress: true`).
  Generated workflows take the group from `pipeline.#Concurrency` in pyrlyn/ci.
- A repository that wants a result for every push to `main` cancels only the other runs:
  `cancel-in-progress: ${{ github.event_name != 'push' }}`.
- Release workflows never cancel mid-run (`cancel-in-progress: false`): a half-cancelled run can
  leave a tag or a version with no release. A newer run waits instead.
- Put `concurrency` in the thin caller only. A reusable workflow sees the caller's `github`
  context, so a group built there from `github.workflow` collides with the caller's own group.

## Secrets

- Secrets shared by several repositories are organization secrets, not per-repository copies.
- After a repository moves to an organization secret, delete its repository-level copy. A
  repository secret with the same name silently overrides the organization one, so a leftover
  copy has to be rotated on its own and drifts from the shared token.
- Pass secrets to reusable workflows explicitly in `secrets:`. The one exception is `website.yml`:
  the [pyrlyn/ci README](https://github.com/pyrlyn/ci#project-websites) requires
  `secrets: inherit` for it.
- Secrets that are per repository by nature, such as a deployment key for a specific website,
  stay repository secrets.

## Permissions

Workflows start from `permissions: contents: read` at the top. Each calling job grants what
the called workflow needs (see the pyrlyn/ci README), and a job that uses `stop-run` grants
`actions: write`. GitHub refuses to start a nested job that asks for more than its caller grants.
