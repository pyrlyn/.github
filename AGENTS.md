# AGENTS.md

If an AGENTS.md or CLAUDE.md exists higher in the tree, follow it too; on conflict, ask the creator.

## What this repo is

The organization repository for [pyrlyn](https://github.com/pyrlyn). This checkout's `origin` is `https://github.com/pyrlyn/.github.git`.

| Path | Role |
| --- | --- |
| `profile/README.md` | Public organization profile rendered on https://github.com/pyrlyn |
| `docs/` | Rules every pyrlyn repository follows: commits, pull requests, AI-assisted code, protected files, CI, releases, fuzzing, CLI UX, completions and man pages, installers, i18n, languages |
| `CONTRIBUTING.md` | Short version of `docs/` |

A repository's own `AGENTS.md`, `CONTRIBUTING.md`, or docs may add more-specific or stricter rules.
Read the [organization policy index](docs/Home.md) and only the relevant
[engineering profiles](docs/profiles/index.md). Project-specific instructions do not silently waive
mandatory organization safety or owner-approval rules. Clarify conflicts with the maintainer.

The README states that GitHub default community-health files (issue and PR templates, `workflow-templates/`) are not in this repo yet, and that `dependabot.yml` is never read from an org `.github` repo.

## Mandatory architecture and reuse

Decompose code into cohesive responsibilities and appropriate packages or modules. Keep
third-party runtime implementations behind adapters with project-owned public contracts and
types; avoid god modules and duplicate behavior. Keep abstractions proportionate.

Before creating reusable code, search authorized implementations across the owner's personal
repositories and all accessible owned organizations, then evaluate suitable external options.
Reuse a compatible canonical implementation; if none is suitable and the scope is clear,
implement a new module and extract reusable behavior when appropriate. Ask the owner when
a material choice or approval is uncertain. Test the boundaries and record material decisions.

Follow the full [architecture boundaries and reuse](docs/architecture-boundaries.md) rule
for every project.

## Tests

Markdown and a profile README only. There is no workflow, script, or schema checker. Do not add a test framework.

## Documentation

Follow the [organization-wide Markdown filename rule](docs/markdown-filenames.md): lowercase
Markdown documentation filenames; preserve only filenames whose exact spelling is required by a
consumer, such as `AGENTS.md`. Keep existing names and references consistent until migrated.

Docs and specs are kept in Obsidian format. The repository root is the vault (`.obsidian/`);
notes live in `docs/` and start from `docs/Home.md`.

- Every note starts with YAML frontmatter: `title` and `tags` (the repository name plus the note
  type: `moc`, `overview`, `architecture`, `module`, `guide`, `reference`, `spec`, `research` or
  `adr`).
- Link notes with relative Markdown links (`[text](Other.md#heading)`), not wiki-links: the pages
  under `docs/` are the organization-wide rules, read on github.com through links from every
  other pyrlyn repository, where wiki-links do not render.
  `.obsidian/app.json` sets `useMarkdownLinks` so Obsidian writes them this way.
- Every new note is linked from `docs/Home.md` or from a note it links to. No orphan notes and no
  broken wiki-links.
- `README.md`, `AGENTS.md`, `CONTRIBUTING.md`, the changelog and the plan files stay plain GitHub
  Markdown.
- A change that alters behavior a note describes updates that note in the same pull request.
