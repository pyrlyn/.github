---
title: Reusable engineering profiles
tags:
  - dot-github
  - moc
---

# Reusable engineering profiles

These profiles apply only where a repository uses the relevant language, build
system, platform or workflow. The repository's root or nested AGENTS.md declares
the relevant profile and keeps exact local commands, tool versions, target
matrix, ABI and feature contracts, fixture paths and acceptance criteria.

Profiles supplement the organization-wide rules in [the policy index](../Home.md).
Repository-specific instructions may be more restrictive or more precise, but
they must not silently waive mandatory organization safety or owner approval
requirements. Report and clarify any conflict with the maintainer.

- [Rust](rust.md)
- [Kotlin and Gradle](kotlin.md)
- [Swift](swift.md)
- [Zig](zig.md)
- [CUE-generated CI](ci-cue.md)
