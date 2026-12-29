---
title: Install, update and uninstall
tags:
  - dot-github
  - reference
---

# Install, update and uninstall

Required behavior for pyrlyn install scripts and for tools that install programs. The same
rules apply to the tool's own installer (`install.sh`, `install.ps1`) and to anything it
installs for the user.

## Discovery and user-scoped installation

Install standalone CLI tools in a documented, stable user-scoped location appropriate to the
platform. The exact directory may differ by operating system; no single cross-platform path
is required. Do not require administrator privileges or modify the machine-wide PATH for a
normal user install.

- Put the executable's containing directory on the current user's PATH when an interactive or
  one-line installer promises a ready-to-use CLI. Make the change idempotent and preserve
  existing entries and their semantics. Update the current shell's PATH when that is possible
  without changing unrelated settings, or tell the user to open a new terminal.
- Document how to locate the executable through the host shell (`command -v`, `Get-Command`)
  and the exact fallback install path. Keep install locations and ownership detectable for
  later update and uninstall, even if the PATH entry was removed.
- Distinguish script-owned installations from executables managed by Homebrew, mise, or other
  package managers. Do not overwrite or remove another installation merely because its name
  matches. Never remove a shared parent directory or user data while uninstalling.
- A download-and-run installer must verify the actual platform and release artifact before
  replacing a binary, and must not modify PATH or the installed program on verification failure.

## Install

- Not installed: install it.
- Already installed and a newer version exists: ask "update?".
  - Yes: run the update below.
  - No: exit without changes.
- Already installed and no newer version exists: print that the program is already installed
  and cannot be installed again, and exit without changes.

## Update

Delete the program's install folder completely, then install the new version fresh. Never
patch files in place or merge old and new files. User data and configuration that live
outside the install folder are kept.

## Uninstall

- Delete the install folder.
- On Windows, also remove the registry entry the install created (the uninstall entry under
  `Software\Microsoft\Windows\CurrentVersion\Uninstall`, and any other key the installer
  wrote).
- Program not installed: print only "program not found" and exit, with no other output and no
  changes.
