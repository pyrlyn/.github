---
title: Pull requests
tags:
  - dot-github
  - reference
---

# Pull requests

## Opening

- Push the branch to the pyrlyn repository itself (`pyrlyn/<repo>`), not to a fork, so CI runs
  with the repository's settings and secrets.
- One pull request per repository per change. A change that touches several repositories (for
  example repinning pyrlyn/ci) is one PR in each, each complete on its own.
- Prefer small, focused PRs; split unrelated changes.
- Title in Conventional Commits form ([commits](commits.md)); it becomes the squash commit on
  `main`.
- The description says what changed and why, and links related issues, PRs and workflow runs.
- A PR that fixes a known breakage says so and links the PR or run that broke it.
- If code in the PR was written with AI assistance, see [AI-assisted code](ai-assisted-code.md).
- English, lines of at most 100 characters, no `Co-Authored-By` in commits.
- Open as a draft while work is in progress: pyrlyn/ci's `pipeline.yml` skips every job,
  including the gate, on draft PRs.

## Review

- CodeRabbit runs on demand only: the central config in `pyrlyn/coderabbit`, or a repository's own
  `.coderabbit.yaml` where it has one, sets `reviews.auto_review.enabled: false`. Ask for a review
  with a `@coderabbitai review` comment when you want one.
- Dependabot PRs and changes to the [stop list](protected-files.md) are handled separately and
  are never merged without review.

## Merging

- Squash merge, with one exception: a release pull request that only bumps the version (the
  release-plz PR, or bump.yml's `release/bump-vX.Y.Z` PR) is merged by rebase, so its one
  version commit lands on `main` unchanged: `gh pr merge --rebase --match-head-commit <head>`
  (bump.yml merges its own PR this way). Never squash it.
- A repository that releases this way allows rebase merging (`allow_rebase_merge`), and the
  `pull_request` rule of its ruleset lists `rebase` in `allowed_merge_methods`
  ([pyrlyn/ci `bump.yml`](https://github.com/pyrlyn/ci/blob/main/docs/reusable-workflows.md)).
- CI must be green on the head commit. The only exception is a failure already known and
  already fixed on `main` (say which one, with a link, in the PR).
- Merge any other PR with `gh pr merge --squash --match-head-commit <sha>`, so nothing pushed
  after the last check is merged unseen.
- Auto-merge is allowed: `gh pr merge --auto --squash --delete-branch --match-head-commit <sha>`.
  It merges only after the required checks pass; the repository must have `allow_auto_merge`
  enabled.
- Never `--admin`: no merge that bypasses the checks or a review.
- No direct pushes to `main`.
- No force-push to a shared branch without the owner's confirmation.

## Branches and worktrees

- Delete your branch after its work reaches `main` (merged pull request): `git branch -d`
  locally plus `git push origin --delete` for the remote, then `git fetch --prune`. Never
  delete or merge a branch you do not own, a branch with someone else's open pull request, or
  a branch checked out in another worktree.
- Work in a separate git worktree per task and lock it (`git worktree lock --reason ...`) so
  another person or agent does not remove it while it is in use.
