---
title: Markdown documentation and Obsidian vaults
tags:
  - dot-github
  - reference
---

# Markdown documentation and Obsidian vaults

The [Markdown filename rule](markdown-filenames.md) applies to all documentation.
Where a repository maintains an Obsidian Markdown vault, keep its declared vault
root and documentation directory. Do not create a vault or invent a directory
layout for a repository that has none.

- Notes use YAML frontmatter with a title and tags for the repository and note
  type (for example, moc, overview, architecture, module, guide, reference, spec,
  research or adr).
- Link every new note from the vault's home or a reachable note. Check internal
  links and embedded assets; do not leave orphan notes.
- Use wiki-links and embeds where the existing Obsidian setup and site renderer
  support them. Use relative Markdown links where the published renderer, GitHub,
  or a repository's documented convention requires them, including this
  organization policy vault. Use Markdown links for external URLs and source
  files.
- README, AGENTS, contribution guidelines, changelog and planning files remain
  ordinary GitHub-readable Markdown unless the repository documents otherwise.
  Preserve the filename required by each tool and update references when moving
  files.
- When behavior changes, update the documentation that describes it in the
  same pull request. Keep instructions and installation steps verifiable.
