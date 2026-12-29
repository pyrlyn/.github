---
title: Verification and acceptance
tags:
  - dot-github
  - reference
---

# Verification and acceptance

Use the repository's documented build, lint, type-check, test and acceptance
commands relevant to the change. Record the revision tested, the environment,
what passed, and any checks that were unavailable. Run required checks on the
actual change, not just an earlier or unrelated revision.

- Do not label unrun, skipped, cancelled or simulated checks as passing.
- Preserve required native or platform-specific tests. A mocked implementation,
  compile-only check or another platform does not establish native UI, runtime or
  permission acceptance.
- If a prerequisite or test environment is unavailable, report the gap and follow
  the repository's approved acceptance alternative where one exists. Do not
  silently waive required checks.
- Back performance or size claims with reproducible, comparable measurements
  against a recorded baseline; distinguish build speed, runtime and artifact
  size.
- Keep exact project test commands, fixtures, platform matrix and stricter
  acceptance requirements in the repository's own instructions. Follow
  [pull request merge rules](pull-requests.md) and [fuzz testing](testing-fuzz.md)
  where applicable.
