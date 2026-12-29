---
title: Zig engineering profile
tags:
  - dot-github
  - reference
---

# Zig engineering profile

Use the repository-pinned Zig compiler and declared build steps. Where the
repository exposes them, run its formatting and test steps (for example
`zig fmt --check` and `zig build test`).

Keep Zig library/CLI/ABI constraints, supported target architectures, fixtures,
binding parity, compiler-backend dependencies and build-mode benchmarks in the
repository's own instructions. A successful compile is not a substitute for its
runtime or interoperability tests.
