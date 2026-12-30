---
title: Protected files (stop list)
tags:
  - dot-github
  - reference
---

# Protected files (stop list)

Some files are owned by the maintainers. Other work, CI migrations
included, must not edit them, even when a change there looks like the obvious fix. Report the
needed change to the owner instead.

- Any remaining legacy `.github/workflows/sync-docs.yml` caller is owner-managed. Do not add or
  reactivate it; retiring it and its generated source is a separate owner-reviewed pull request.
  Preserve legitimate project website publication workflows. See
  [product documentation publication](ci-and-infra.md#product-documentation-publication).
- `.github/dependabot.yml` - owned by the maintainers: update schedule, groups, cooldowns and
  ignores.
- `.github/workflows/dependabot.yml`, the Dependabot auto-merge caller - owned by the
  maintainers: it decides which Dependabot PRs merge unattended (patch updates after green CI).
  The token CLI, the package manager and the coding agent each keep a local copy today; pyrlyn/ci's `dependabot-automerge.yml`
  is the shared version. Moving a repository to it is also the owner's change.

Rules:

- Migration or refactoring work never merges Dependabot PRs. They go through the repository's
  auto-merge flow or a maintainer's review.
- A change to one of these files is its own pull request, reviewed by the owner; it is never
  bundled into other work.
- Example: the coding agent pins `wasmtime` to the major version extism works with (`Cargo.toml`), so
  Dependabot's wasmtime major bumps need an `ignore` entry in `.github/dependabot.yml`. The
  owner adds it; a PR that only needed CI to pass does not.
