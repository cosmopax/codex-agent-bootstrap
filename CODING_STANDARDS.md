# CODING_STANDARDS.md — Style & Patterns

## General
- Strive for clarity, small functions, strong typing, explicit errors.
- Prefer pure functions where reasonable; isolate side-effects.

## Python
- Type hints mandatory; pass `mypy --strict` or pyright strict.
- Structure: `src/` layout; no logic in `__init__.py`.
- Logging: `logging` module, not prints; configurable levels.
- Virtualenv via `uv` or `venv`; pin versions.

## TypeScript/Node
- TS strict; avoid `any`.
- ESM modules; `pnpm` as default package manager.
- Lint before commit; format via prettier.

## C++/Rust
- C++20 with `-Wall -Wextra -Werror` in CI; sanitizers on debug.
- Rust: Clippy must pass; deny `warnings` in CI for core crates.

## Commit Hygiene
- One logical change per commit.
- Update docs/tests alongside code.
