---
title: Overview
tags:
  - dot-github
  - overview
---

# Overview

`pyrlyn/.github` is the organization repository of [pyrlyn](https://github.com/pyrlyn). It
holds the public organization profile, the development rules every pyrlyn repository follows,
and a few configuration files that GitHub and other services apply across the organization.
It contains Markdown, YAML and JSON only: there is no code, no build and no workflow.

It is for anyone who contributes to a pyrlyn repository, and for maintainers who set up a new
repository and need the shared rules and presets.

## What is in the repository

| Path | Role |
| --- | --- |
| [`profile/README.md`](../profile/README.md) | Public organization profile shown on <https://github.com/pyrlyn> |
| [`docs/`](.) | The rules, one page per topic; [Home](Home.md) lists them |
| [`CONTRIBUTING.md`](../CONTRIBUTING.md) | Short version of the rules |
| [`.github/FUNDING.yml`](../.github/FUNDING.yml) | Funding links for the "Sponsor" button (Patreon today; the other platforms are commented out) |
| [`renovate-config.json`](../renovate-config.json) | Shared Renovate preset |
| [`renovate.json`](../renovate.json) | This repository's own opt-in to that preset |
| [`.coderabbit.yaml`](../.coderabbit.yaml) | Synced copy of the central CodeRabbit config |
| [`plan.md`](../plan.md) and the other plan files | Open, finished and proposed work |

## How it reaches other repositories

```mermaid
flowchart LR
    repo["pyrlyn/.github"]
    profile["profile/README.md"]
    health["CONTRIBUTING.md<br>.github/FUNDING.yml"]
    preset["renovate-config.json"]
    rules["docs/ rule pages"]
    org["Organization page<br>github.com/pyrlyn"]
    defaults["Repositories without<br>their own copy"]
    renovate["Repositories with a<br>renovate.json that extends the preset"]
    readers["Each repository's AGENTS.md,<br>CONTRIBUTING.md and docs"]

    repo --> profile --> org
    repo --> health --> defaults
    repo --> preset --> renovate
    repo --> rules --> readers
```

- **Organization profile.** GitHub renders `profile/README.md` on the organization page.
- **Community health defaults.** GitHub applies `CONTRIBUTING.md` and `.github/FUNDING.yml` to
  every repository of the organization that has no copy of its own. Issue and pull request
  templates, `SECURITY.md` and `workflow-templates/` would be applied the same way, but none
  exist here yet; the [README](../README.md) asks for them to be added in a separate, reviewed
  pull request.
- **Renovate preset.** A repository opts in with a `renovate.json` that extends
  `local>pyrlyn/.github:renovate-config`. [Renovate](renovate.md) describes what the preset
  sets.
- **Rule pages.** Other repositories link to the pages under `docs/` by path and URL. A
  repository's own `AGENTS.md`, `CONTRIBUTING.md` or docs may add to the rules; where they
  disagree, the more specific document wins and should link back here.

> [!warning]
> The rule pages are linked from other repositories by their paths. Do not rename or move a
> file under `docs/`, and keep heading anchors that are linked, such as
> [`pull-requests.md#merging`](pull-requests.md#merging) and
> [`ci-and-infra.md#concurrency`](ci-and-infra.md#concurrency).

Two things are not read from here:

- `.coderabbit.yaml` is only a synced copy. CodeRabbit reads the central configuration from
  `pyrlyn/coderabbit` for every repository without its own file.
- `dependabot.yml` is read by GitHub only from each repository itself, never from an
  organization `.github` repository.

## Working in this repository

The only program needed is git ([toolchain.md](../toolchain.md)). There is nothing to build,
no test framework and no CI workflow, and [AGENTS.md](../AGENTS.md) says not to add a test
framework. Changes go through a pull request like in any other pyrlyn repository
([Pull requests](pull-requests.md), [Commits](commits.md)).

## Current state

The rule pages and the configuration above are in use. Open work is tracked in
[plan.md](../plan.md):

- T2: some statements about other repositories' release workflows in
  [Releases](releases.md) and [Pull requests](pull-requests.md) are known to be stale.
- T5: [Pull requests](pull-requests.md) does not yet state the secrets tradeoff of pushing
  branches to the organization repository instead of a fork.
- T7: the pinning rule in [CI and pyrlyn/ci](ci-and-infra.md#pinning) is recorded as
  contradicting a check in pyrlyn/ci and waits for the owner's decision.
- T8: the Renovate preset does not pin action digests and leaves out some managers.
- T9: there is no organization-wide `SECURITY.md`.
