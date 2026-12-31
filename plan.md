# pyrlyn/.github

<https://github.com/pyrlyn/.github>

Org-level default repository for the pyrlyn organization: the public org profile README and org-wide development guideline docs (commits, PRs, CI, releases, fuzzing, CLI UX, installers, i18n, languages, protected files) plus CONTRIBUTING.md.

| # | Status | Priority | Complexity | Readiness | Agent |
| --- | --- | --- | --- | --- | --- |
| T2 | todo | P1 | 3 | 20% | |
| T5 | todo | P3 | 1 | 0% | |
| T8 | todo | P2 | 1 | 50% | |
| T9 | todo | P2 | 1 | 0% | |

Audit note (2026-10-07): no workflows exist in this repo, so there is no workflow security surface
here (still true on 2026-12-31).

### T2. Fix stale workflow facts in the release/CI docs

`docs/ci-and-infra.md:42-44` lists the coding agent among dist-generated repos (it has a hand-written `release.yml`, no `build-setup.yml`); `docs/releases.md:39` names runa's nonexistent `release-manual.yml` (it has `bump.yml`); `releases.md:37` omits the coding agent's `bump.yml`; `ci-and-infra.md:45` names the package manager's nonexistent `verify.yml`; `releases.md:72` says runa's dist tap is `listepo/homebrew-runa` (404) when `dist-workspace.toml` says `pyrlyn/homebrew-tap`; `releases.md:70-71` describes the tap's `sync-rtok.yml` which no longer exists. Done means: every statement about a repo's workflows matches that repo's actual `.github/workflows/`.

Audit 2026-10-19: the `ci-and-infra.md` dist list, the package manager `verify.yml` and runa `release-manual.yml`
are fixed. Still stale: no repository calls pyrlyn/ci's `release-plz.yml` any more (all four use
`bump.yml`), so `releases.md:10-14,21-33` and `pull-requests.md:28-31` describe a flow nobody
runs, and the coding agent has no `release-plz.toml` although `releases.md:5-6` implies every repo has one;
`releases.md:70-71` names the tap's `sync-rtok.yml`, but pyrlyn/homebrew-tap has no workflows.
Severity: low.

Audit 2026-12-31: larger than before, because pyrlyn/ci now holds a CUE module and a small set of
reusable workflows (`ci`, `ci-command`, `ci-comment`, `ci-report`, `cloudflare-static`, `publish`,
`website`, `website-preview`) and one action (`stop-run`). Priority raised to P1: every repository
is told to follow these pages. Still stale:

- [ ] `docs/ci-and-infra.md`, "What lives in pyrlyn/ci": lists workflows and actions that no longer
  exist there (`pipeline.yml`, `ci-rust.yml`, `release-plz.yml`, `bump.yml`, `gate` and others) and
  links the removed `docs/reusable-workflows.md`.
- [ ] `docs/ci-and-infra.md`, "Pinning": says Dependabot moves the pins; `ci/cue/gen.sh update` and
  Renovate do.
- [ ] `docs/ci-and-infra.md`, "Secrets": forbids `secrets: inherit`, which the pyrlyn/ci README
  requires for `website.yml`.
- [ ] `docs/releases.md`: describes release-plz and cargo-dist, while ketch, cox, runa and rtok have
  no root `release-plz.toml` or `dist-workspace.toml`; names the tap's `sync-rtok.yml`, which does
  not exist.
- [ ] `docs/pull-requests.md`: names `pipeline.yml`, `bump.yml` and the removed workflow page.

### T5. State the secrets tradeoff of org-repo branches

`docs/pull-requests.md:5-6` directs contributors to push branches into the org repo (not forks) so CI runs with repo secrets; that deliberately exposes secrets to everyone with write access. Done means: the doc says this tradeoff explicitly.

## Audit 2026-10-19

Three passes over `main` at 07913ea: (1) module walk, (2) trust boundaries (what this repo
applies to other repos: community-health defaults and the Renovate preset), (3) docs against the
live repositories. Fixed in the audit PR (branch `fix/dotgithub-audit-2026-10-19`), docs only:
the "infra" name for pyrlyn/ci and its action list (closes T1), dist and release-workflow facts
(part of T2), the coding agent#71, the installer prompt nesting, and the README community-health claim (closes
T3 and T4; the profile is English now).

### T8. Make the Renovate preset match the pinning rules

`renovate-config.json` enables `github-actions` without `helpers:pinGitHubActionDigests`, so
Renovate keeps tag references even though this repo's docs require full SHAs for external actions.
`enabledManagers` also leaves out `pep621`, so Python projects such as pyrlyn/tools (`uv.lock`) and
pyrlyn/checker (`pyproject.toml`) get no updates. The npm, mise, gradle-wrapper and custom regex
managers were added in #23 and #27. Severity: low. Done means: digest pinning on for external
actions, the managers that the org's repositories actually use are enabled, and `docs/renovate.md`
says so. Merging it opens PRs across the org, so it needs the owner's go-ahead.

### T9. Add an org-wide security policy

There is no `SECURITY.md`, so no pyrlyn repository without its own shows a private way to report
a vulnerability. Severity: low. Done means: a `SECURITY.md` (GitHub private vulnerability
reporting or a contact), added in its own reviewed PR as `README.md` asks, and listed there.

## In progress (2026-12-31)

- [#28](https://github.com/pyrlyn/.github/pull/28): the Pyrlyn logo in the README and the profile.
- The move of all repositories to pyrlyn/ci; T2 describes its result and is finished after it.
