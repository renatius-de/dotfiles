---
name: git-configuration
description: "Use when changing this repository's global Git configuration, ignore rules, or local override contract."
applyTo: "git/config,git/ignore,git/delta.gitconfig"
---

# Git Configuration Standards

## Scope

Apply to tracked `git/config`, `git/ignore`, and `git/delta.gitconfig`, installed as symlinks to `~/.gitconfig` and `~/.gitignore`, plus the `~/.gitconfig.local` override. Preserve shared/local separation. For Git installation targets, also follow repository Makefile standards.

## Required behavior

- Verify option names, sections, and the minimum supported Git version before editing; keep the existing 4-space indentation and section order, with `[include]` entries last.
- Keep credentials, tokens, per-machine identity, and machine-specific settings out of tracked files; put them in `~/.gitconfig.local`, which stays the last `[include]` so it overrides shared values. Do not read or reproduce its contents in reports.
- Keep `user.useConfigOnly`, `pull.ff = only`, `clean.requireForce`, and `merge.conflictStyle` unless the change explicitly targets them. Explain and obtain approval before weakening safety defaults or adding aliases that force-push, hard-reset, or delete data.
- Keep aliases short, documented by their expansion, and free of hidden side effects.
- Keep `git/ignore` to machine-wide patterns (OS, editor, tool artifacts); put project-specific patterns in that project's `.gitignore`. Keep the `/GitAttributesRepository`, `/GitIgnoreRepository`, `/GitTemplate`, and `/template` entries in `git/.gitignore`.

## Do not

- Do not edit `~/.gitconfig`, `~/.gitignore`, or `~/.gitconfig.local` directly; edit the tracked files.
- Do not edit or commit the cloned `GitAttributesRepository/` or `GitIgnoreRepository/` contents.
- Do not assume a missing `~/.gitconfig.local` should be created or populated.

## Verification

- Parse the tracked file without touching the user's configuration:

  ```bash
  git config --file git/config --list --show-origin
  ```

- Preview installation with `make -n -C git install`. If Git, `delta`, or required includes are unavailable, report the exact limitation rather than claiming validation succeeded.
