# AI Agent Guidance

This document is intended for AI assistants working on this repository. It describes the repository’s purpose, the expected maintenance patterns, and the safe boundaries for edits.

## Purpose

This repository holds personal dotfiles and installation logic for macOS and Linux systems. It relies on a symlink-based installation flow and a set of `Makefile` targets to manage configuration, package installation, and filesystem setup.

## Core Principles

- Keep changes focused on the relevant module and its configuration files.
- Prefer updating repository files over editing files in `$HOME` directly.
- Keep the workflow aligned with the existing Makefile structure and module boundaries.
- Avoid introducing unrelated scripts, dependencies, or abstractions.
- Preserve the repository’s personal-system focus and avoid assumptions beyond the configured toolchain.

## Important Paths

- `Makefile` — root orchestration entry point
- `make/common.mk` — shared Makefile helpers and common variables
- `config/` — configuration modules
- `git/` — Git configuration and repository setup
- `misc/` — utility scripts and Java/tooling setup
- `ssh/` — SSH configuration and local overrides
- `vim/` — Neovim configuration
- `zsh/` — Zsh configuration and plugin management
- `README.md` — project overview
- `docs/MAKEFILE.md` — Makefile-oriented documentation

## Recommended Commands

```bash
make install
make upgrade
make clean
make -C zsh install
make -C vim install
make -C git install
make -n install
```

## Best Practices

Keep changes small and module-specific, avoid destructive changes to `$HOME`, reuse `make/common.mk` helpers, keep docs aligned with Makefile behavior, and validate with `make -n install`. Follow `.github/instructions/makefile-standards.instructions.md` for Makefile edits.

## Scope

Makefile orchestration, symlink installation, shell/Git/SSH/Vim/Zsh modules, and project documentation.

## Related Documentation

- [README.md](README.md)
- [CONTRIBUTING.md](CONTRIBUTING.md)
- [SECURITY.md](SECURITY.md)
- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)
- [docs/MAKEFILE.md](docs/MAKEFILE.md)
