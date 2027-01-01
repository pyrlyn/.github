---
title: pyrlyn/.github documentation
tags:
  - dot-github
  - moc
aliases:
  - Home
---

# pyrlyn/.github documentation

Map of the notes in this vault. The vault root is the repository root; notes live in `docs/`.

## Start here

- [Overview](Overview.md) - what this repository is, what GitHub and other tools read from it,
  and what is still open.

## Rules every pyrlyn repository follows

Working on a change:

- [Commits](commits.md) - message format and history.
- [Pull requests](pull-requests.md) - opening, review, merging, branches and worktrees.
- [AI-assisted code](ai-assisted-code.md) - when a pull request must disclose it.
- [Markdown filenames](markdown-filenames.md) - lowercase documentation names and tooling exceptions.
- [Markdown documentation and Obsidian vaults](markdown-vault.md) - vault rules and links.
- [Architecture boundaries and reuse](architecture-boundaries.md) - mandatory module boundaries,
  adapter contracts, and reuse-first decisions.
- [Verification and acceptance](verification.md) - evidence for tests and performance claims.
- [Protected files (stop list)](protected-files.md) - files other work must not edit.
- [Language of repository content](languages.md) - everything committed is in English.

CI, dependencies and releases:

- [Toolchains and dependencies](toolchains.md) - repository-pinned tools and tasks.
- [CI and pyrlyn/ci](ci-and-infra.md) - reusable workflows, pinning, concurrency, secrets,
  permissions.
- [Renovate](renovate.md) - the shared preset and how a repository opts in.
- [Releases](releases.md) - release workflows, version semantics, Homebrew tap.
- [Fuzz testing](testing-fuzz.md) - cargo-fuzz layout, toolchain, targets, CI.

Command-line tools:

- [CLI output](cli-ux.md) - colors, emoji, human versus machine output.
- [Man pages and shell completions](cli-completions-and-man.md) - what every CLI ships.
- [Install, update and uninstall](installers.md) - required installer behavior.
- [Localization](i18n.md) - gettext catalogs and the fallback rules.

## Optional engineering profiles

- [Reusable engineering profiles](profiles/index.md) - language and CI rules, only where relevant.

## Root files

- [README.md](../README.md) - index of the guidelines and what is deliberately not here.
- [CONTRIBUTING.md](../CONTRIBUTING.md) - the short version of the rules; GitHub's default for
  repositories without their own.
- [AGENTS.md](../AGENTS.md) - how to work in this repository.
- [profile/README.md](../profile/README.md) - the public organization profile.
- [plan.md](../plan.md), [todo.md](../todo.md), [done.md](../done.md),
  [roadmap.md](../roadmap.md), [ideas.md](../ideas.md) - open, finished and proposed work.
- [toolchain.md](../toolchain.md) - programs needed to work here.
