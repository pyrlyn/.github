---
title: Markdown filenames
tags:
  - dot-github
  - reference
---

# Markdown filenames

This naming rule applies to all pyrlyn repositories and all contributors, including coding agents.

- Use lowercase names for Markdown documentation files, including `readme.md`, `home.md`,
  `status.md`, `changelog.md`, and `contributing.md`. Use kebab-case for multiple words.
- Preserve the exact filename of a tool-discovered instruction or community-health file when
  its consumer requires that spelling, for example `AGENTS.md`, `CLAUDE.md`, `SKILL.md`, or the
  organization profile `profile/README.md`. Do not rename these merely for casing.
- When migrating existing filenames, update every reference in Markdown, Obsidian, code, tests,
  release scripts, CI, and site generation. Preserve published URLs where needed, check for
  case-insensitive collisions, and verify on a case-sensitive filesystem before merging.
- Keep a short root `AGENTS.md` in each repository pointing to this canonical policy. Preserve
  valid, repository-specific instructions rather than copying the entire organization policy.

Existing uppercase documentation names may remain until their consumers and links have been
migrated together. Do not perform unrelated filesystem renames during another task.
