---
title: CUE-generated CI engineering profile
tags:
  - dot-github
  - reference
---

# CUE-generated CI engineering profile

Use [the organization CI rules](../ci-and-infra.md). The generated workflow YAML
is an output, not an independently edited source. Change the CUE definitions,
regenerate, check parity, and commit both together.

Many repositories expose `bash ci/cue/gen.sh`, `bash ci/cue/gen.sh check` and
`bash ci/cue/gen.sh update`; others expose project-specific mise tasks. Use the
actual documented generator, pins and check commands. Do not assume this layout
for repositories with another generator structure.

Use configured workflow lint and hooks where present (for example arbitre,
jactionlint, shellcheck or hk). Do not replace the repository's lint tool or
baseline as part of an unrelated task.
