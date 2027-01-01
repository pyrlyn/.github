---
title: Releases
tags:
  - dot-github
  - reference
---

# Releases

A pyrlyn binary is released as a git tag plus a GitHub Release with prebuilt archives. Each
repository has its own `release.yml`; pyrlyn/ci has no shared release workflow. The table was
checked against the repositories on 2027-01-01.

| Repository | Inputs of `release.yml` | What a real run leaves |
| --- | --- | --- |
| [rtok](https://github.com/pyrlyn/rtok) | version level, stable or prerelease, prerelease name, dry run | A draft Release and a pull request with the version commit |
| [ketch](https://github.com/pyrlyn/ketch) | dry run | A draft prerelease |
| [zbmk](https://github.com/pyrlyn/zbmk) | dry run | A draft Release |
| [cargo-slim](https://github.com/pyrlyn/cargo-slim) | version level, publish | A published Release |
| [rust-crates](https://github.com/pyrlyn/rust-crates) | tag of one crate | The crate on crates.io and its published Release |

The `release.yml` of rust-crates needs the tag and the draft that its `bump.yml` creates, and that
calls a shared workflow which pyrlyn/ci no longer has. Other repositories have a `release.yml` of
their own too; read it there.

[cox](https://github.com/pyrlyn/cox) and [runa](https://github.com/pyrlyn/runa) have no release
workflow at the moment. runa still has a `scripts/release.sh` that starts a `bump.yml`, which does
not exist in the repository any more.

## Principles

- A release is started by hand (`workflow_dispatch`). In rtok, ketch, zbmk and cargo-slim the run
  is a dry run unless the person who starts it says otherwise.
- What ships is what was tested: the workflow checks the built program on each target before it
  packages it.
- No release without all targets: these four create the Release after every target has built, so a
  failed build leaves no tag and no Release.
- A draft is published by hand after review. Publishing it creates the tag in ketch, zbmk and for a
  stable rtok release; a prerelease of rtok is tagged by the run.
- Release workflows never cancel mid-run ([concurrency](ci-and-infra.md#concurrency)).

## Version bump semantics

Versions follow SemVer: a fix raises the patch, a feature the minor, a breaking change the major.
Choose commit types accordingly ([commits](commits.md)): `fix:`, `feat:`, and `!` or
`BREAKING CHANGE:`. In rtok and cargo-slim the person who starts the release picks the level. In
ketch and zbmk the version is the one in the source, raised before by a pull request; a real run
stops if it is already tagged.

## Homebrew tap

Formulae and casks live in [pyrlyn/homebrew-tap](https://github.com/pyrlyn/homebrew-tap). A
release is complete only when the tap points at it. The release workflows of rtok and ketch do not
update the tap:

- `Formula/rtok.rb`: run `python3 scripts/sync-rtok.py --apply` in the tap after the Release is
  published. It checks the archives against `SHA256SUMS` and updates the formula; the change goes
  through a pull request in the tap.
- `Casks/ketch.rb` is maintained by hand.
