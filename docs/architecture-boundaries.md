---
title: Architecture boundaries and reuse
tags:
  - dot-github
  - architecture
---

# Architecture boundaries and reuse

These requirements apply to all projects, across languages and platforms. They are mandatory,
not an optional engineering profile. Apply them proportionately to the size and purpose of a
project. More-specific rules may strengthen them; do not silently waive them.

## Reuse before creating

Before introducing a new reusable library, tool, subsystem, or service:

1. Inventory relevant implementations in the owner's personal repositories and **all**
   accessible organizations and repositories owned by the owner, not only the current
   organization. Search authorized repositories, package registries and documentation;
   verify actual capabilities, compatibility, license, version and test coverage. State any
   inaccessible scope; do not bypass access restrictions or claim a complete search when it
   was not possible.
2. Reuse a compatible internal implementation as the canonical dependency. Extend the
   existing component when that is the appropriate place for the behavior. Never recreate a
   working shared library or maintain competing copies simply because they are in different
   repositories.
3. If no suitable internal implementation exists, evaluate reputable external libraries or
   services against the actual requirements, maintenance, security, licensing, compatibility,
   cost and testing needs. Keep runtime dependencies behind the boundaries below. Respect
   existing dependency-approval rules; ask the owner to choose when the tradeoff, scope, cost,
   compatibility, or third-party approval is uncertain. No sign-ups, purchases, disclosure of
   private project data, or permission expansion is implied by this rule.
4. If evidence shows no suitable internal or external implementation and the scope is clear,
   implement the smallest appropriate new module without an additional approval request.
   When the behavior can independently serve multiple projects, extract it into a reusable
   package, module or repository with a clear contract rather than embed a private duplicate.
   Document the contract, ownership, tests and versioning as appropriate. Follow normal
   authorization and publication rules; this is not permission to create public projects or
   publish packages without the owner's approval.

Record the candidates considered and the decision in the appropriate architecture note or
ADR for new reusable components or materially changed dependency boundaries. Already-approved
routine reuse does not need a new ADR or a fresh approval.

## Responsibilities and module boundaries

- Organize code into cohesive responsibilities, with packages or modules where the codebase
  benefits from a stable boundary. Keep each component small enough to understand, test and
  change independently; avoid god modules, unrelated concerns and circular dependencies.
- Define business/domain behavior, public contracts and shared types in project-owned code.
  Presentation, orchestration, persistence, networking, platform integration and infrastructure
  have separate responsibilities. Keep dependency direction toward stable contracts; do not
  make domain rules depend on the UI, transport, database or concrete service.
- Reuse shared behavior rather than copy it. Fix defects in the canonical implementation,
  add a regression test there, and let consumers use that implementation. Extract meaningful
  duplication when a common responsibility and interface are established; do not force
  unrelated code into a generic component merely because it currently looks similar.
- Scale boundaries to the project. A small clear module or function can be the right
  abstraction. Do not introduce layers, interfaces, inheritance, wrappers or generic
  frameworks that add no necessary separation, variation or testability.

## Third-party runtime dependencies

- Isolate third-party runtime libraries, services, SDKs, frameworks and platform-specific
  implementation details behind suitable project-owned boundaries or adapters.
- Use project-owned interfaces, types, values and errors at the domain and public module
  boundaries. Map vendor-specific DTOs, exceptions and other concrete types in the adapter.
  Do not expose vendor types, global clients, or implementation details through an unrelated
  public API. An adapter's integration-internal API may use the vendor's types where needed.
- Select and construct implementations in an explicit composition root or equivalent
  initialization boundary; inject the contract into consumers. Keep configuration, resource
  ownership, cleanup and failure handling at the appropriate boundaries.
- Use a narrow, purposeful interface rather than blindly wrapping an entire library.
  Language builtins, standard-library primitives and types, and test-only libraries do not
  require pointless adapters. Preserve the framework-required native entry point while
  separating product logic from it.

## Verification and review

For each affected change:

- Identify the canonical responsibility, dependency direction, reuse decision and any
  new or changed public contract in the review. Check that no duplicated domain logic,
  unauthorized dependency, or leaked vendor type has appeared.
- Test core behavior independently of third-party runtimes using the owned contract.
  Add contract tests for adapters and real integration tests where the dependency or
  platform behavior matters, including relevant failure cases. Use realistic fixtures and
  verify that replacements obey the same contract; mocks alone do not establish integration
  compatibility.
- Keep relevant existing unit, integration, regression and build checks intact. Run
  the normal project verification and CI on the changed code; report actual results and
  any skipped, unavailable or unverified checks. Do not suppress tests or claim that a
  layer is isolated or reusable without evidence.
- Where practical, use existing import/dependency rules, architecture tests or static
  analysis to prevent boundary violations and duplicated code. Add narrow checks for
  established invariants when warranted; do not introduce a heavyweight architecture
  framework or tooling merely to satisfy the rule.

See [verification and acceptance](verification.md) and
[toolchains and dependencies](toolchains.md) for related project-independent requirements.
