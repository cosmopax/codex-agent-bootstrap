# PROJECT_CONTEXT.md — Shared Project Knowledge

## Scope
- Domain: automation, robotics, digital biology, medicinal neurochemistry (GABAergic focus), and AI/LLM tooling.
- Target stacks (examples): Python (3.11+), Node.js (LTS), C++20, Rust 1.79+, Bash/Zsh.

## Conventions
- Use **English** for code and docs; include German translations inline if user asks.
- Paths: prefer `${HOME}/Desktop/projx/<repo>` on macOS/Linux.
- Reproducibility: lock dependencies (uv/poetry/pnpm/cargo.lock).

## Tooling Baseline
- Git required. CI: GitHub Actions.
- Python: `uv` or `poetry` + `pytest`, `ruff`, `mypy` (or pyright).
- Node: `pnpm` + `eslint`, `tsc`, `vitest/jest`.
- C++: `cmake` + `ctest`; static analysis where available.
- Docs: Markdown with mermaid where helpful.

## Acceptance Criteria (generic)
- Feature works as specified in issue/PR.
- All checks in TESTING_GUIDE.md pass on Linux/macOS.
- PR summary includes benchmarks/evidence where pertinent.

## External Knowledge
- Prefer primary docs & standards; annotate with DOI/links when non-trivial.
