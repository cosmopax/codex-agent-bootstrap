# TESTING_GUIDE.md — Verification & Commands

## Universal (run all on each PR)
- Static checks → Type checks → Unit tests → Integration tests (if any).

## Python
- Setup: `uv sync`  (fallback: `pip install -r requirements.txt`)
- Lint: `ruff check .`
- Type: `mypy --strict` or `pyright`
- Test: `pytest -q`
- Coverage target: ≥ 80% for touched files

## Node/TS
- Setup: `pnpm install`
- Lint: `pnpm lint`
- Type: `pnpm typecheck`
- Test: `pnpm test`

## C++/Rust
- C++: `cmake -S . -B build && cmake --build build && ctest --test-dir build -j`
- Rust: `cargo test --all --locked && cargo clippy -- -D warnings`

## CI Expectations
- Provide minimal CI (GitHub Actions) to run the suite on push and PR.
