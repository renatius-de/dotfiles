---
name: code-quality-complexity
description: "Use for implementation work across languages; reduce complexity, prefer early exits, and keep logic readable and maintainable."
applyTo: "**"
---

## Scope

Applies to implementation, refactoring, and bug fixes across project code, scripts, configuration, and automation. Covers structure and maintainability, not OpenAPI contracts, README approval, or documentation language.

## Required behavior

- Reduce cyclomatic and cognitive complexity. Keep nesting to at most two conditional levels; use guard clauses/early returns and extract clear, single-purpose helpers for complex behavior.
- One job per function: if its name needs "and", split it.
- Prefer direct, declarative solutions over cleverness or needless abstraction. Keep control flow explicit.
- Names say what, not how: `calculateInvoiceTotal`, not implementation or program details.
- Comments explain why; the code already shows what.
- Stranger test: someone new must be able to follow the code without asking.
- Write English errors that explain what failed, why, and relevant context without exposing sensitive data.

## Do not

- Avoid needless abstraction, deep nesting when guards/helpers simplify it, generic errors when specifics are available, unclear names, and mixed responsibilities.

## Quality standard

Favor readable, maintainable logic that is easy to follow in one pass; use the simplest correct solution consistent with project conventions.
