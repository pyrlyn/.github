---
title: Toolchains and dependencies
tags:
  - dot-github
  - reference
---

# Toolchains and dependencies

Use the versions and tasks committed by the repository. Where mise manages the
toolchain, install declared tools through mise and use its configured task
entrypoints instead of unpinned global tools or ad hoc commands.

- Keep configuration, lockfiles, generated configuration and CI pins consistent.
  See [Synchronizing mise versions](renovate-mise.md) for Renovate changes.
- Do not change global tool installations, system configuration or another user's
  environment as an incidental part of a repository task.
- When a toolchain needs a platform SDK or an installation that cannot be managed
  by mise, follow the documented repository-specific method and record the exact
  version and prerequisite. Do not guess.
- A temporary tool for a documented test must be scoped to the task; never make an
  unrequested persistent toolchain change.
