---
title: Swift engineering profile
tags:
  - dot-github
  - reference
---

# Swift engineering profile

Use the repository's documented Swift toolchain and platform SDKs. For SwiftPM
projects, run the documented build and test commands (for example `swift test`).
For Xcode projects, use the repository's documented scheme, SDK, destination and
test configuration rather than inventing a generic Xcode invocation.

Retain exact platform support, entitlements, signing, framework and UI acceptance
requirements locally. A compile-only test is not proof of native interaction,
permissions or visual acceptance.
