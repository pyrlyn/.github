---
title: Renovate
tags:
  - dot-github
  - reference
---

# Renovate

pyrlyn uses the hosted [Mend Renovate GitHub App](https://github.com/apps/renovate), which is
free for open-source and public repositories (no paid plan).

`renovate-config.json` in this repository is the shared preset. A repository opts in with a
`renovate.json` in its root:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["local>pyrlyn/.github:renovate-config"]
}
```

The preset enables the cargo, github-actions, npm, mise and gradle-wrapper managers, keeps
automerge off (`automerge` and `platformAutomerge` are `false`), and runs once a week on
Monday, Europe/Kiev (the whole day, not only the hours before 06:00, so every opted-in
repository has time to be processed). It allows 10 open pull requests at a time. Updates
younger than 7 days wait. A Dependency Dashboard issue lists pending updates.

Gradle pinned in `mise.toml` is grouped with the Gradle wrapper so the two stay in step.
`min_version` in `mise.toml` / `.mise.toml` and the package URL in `hk.pkl` are updated
through regex custom managers (the mise manager does not see them).

See [Synchronizing mise versions](renovate-mise.md) for how Renovate keeps mise versions
in step across configuration, CUE and workflows.

Hosted Renovate cannot refresh `mise.lock` (it needs an unsafe execution only self-hosted
setups may allow); it still bumps the versions in `mise.toml`.
