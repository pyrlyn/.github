---
title: Kotlin and Gradle engineering profile
tags:
  - dot-github
  - reference
---

# Kotlin and Gradle engineering profile

Use the committed Gradle wrapper and repository-pinned JDK, Kotlin, Gradle and
toolchain versions. Run the repository's documented Gradle or mise tasks (for
example `./gradlew check` or the relevant module's test task).

For Kotlin Multiplatform, preserve the declared source sets and platform targets.
Run the corresponding native tests on their supported target environment; JVM
tests alone do not establish Kotlin/Native acceptance. Keep the exact Gradle
modules, test names, supported platforms and native dependencies in local rules.
