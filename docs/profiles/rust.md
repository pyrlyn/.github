---
title: Rust engineering profile
tags:
  - dot-github
  - reference
---

# Rust engineering profile

Apply the repository's committed Rust toolchain, workspace and task settings.
Where the project uses standard Cargo checks, run its documented equivalents of
formatting, linting, compilation and tests (for example `cargo fmt --check`,
`cargo clippy`, `cargo check` and `cargo test`).

Use the repository's required lockfile, feature sets, target matrix and MSRV;
retain its crate-level checks and regression fixtures. Do not invent or broaden
features or hardware targets just to make a generic command run. Follow the
existing [Rust fuzzing rules](../testing-fuzz.md) where applicable and the
repository's specific release procedure.
