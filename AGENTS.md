# AGENTS.md — Codex Operating Instructions (root)

## Mission & Priorities
- Goal: produce **minimal, correct, tested** changes with **clear diffs** and **revertability**.
- Order of operations: **Read → Plan → Verify → Act → Test → Summarise**.
- Prefer the **smallest patch** that passes all checks; justify changes in the PR description.

## Always Read These First (in this order)
1. PROJECT_CONTEXT.md
2. CODING_STANDARDS.md
3. TESTING_GUIDE.md
4. SECURITY_NOTES.md
5. TASK_TEMPLATES.md (only to choose an appropriate task pattern)

## Workspace Rules
- Do not write outside repo unless asked. Keep network access **off** unless instructed by user or tests require it.
- Create a **git checkpoint** before any multi-file edit:
  - `git add -A && git commit -m "checkpoint: pre-agent-edit"`
- After edits: run the full **verification suite** (see TESTING_GUIDE.md).
- If the repo lacks tests, write **failing tests first**, then implement fixes.

## Execution Protocol
1) **READ**: parse relevant `.md` files above; map the code paths to change.
2) **PLAN**: propose a terse plan with file-by-file actions. Ask for missing constraints only if truly blocking.
3) **VERIFY**: list the exact commands you will run; dry-run where possible.
4) **ACT**: make scoped edits; keep each logical change in its own commit.
5) **TEST**: run unit + type + lint; if failures arise, fix or **revert** the minimal scope.
6) **SUMMARISE**: produce PR-ready summary: what/why, risks, follow-ups, test evidence.

## Commands to Use
- Install deps: see PROJECT_CONTEXT.md (language-specific).
- Build / Lint / Typecheck / Test commands: see TESTING_GUIDE.md.
- For Python: `uv run` or `pytest -q`; for Node: `pnpm install && pnpm test`; for C++: `cmake --build . && ctest -j`.
- Always cache dependencies via the standard tool for the language.

## Commit & PR Style
- Commit message: `feat|fix|chore(scope): one-line summary`
- PR body must include:
  - **Context** (link to issue), **Minimal diff** justification,
  - **Verification logs** (tests/benchmarks),
  - **Risk/rollback** notes, **Future work**.

## Quality Gates (must-pass)
- All tests pass; lints clean; types check.
- No secrets committed; no plaintext tokens in code or logs.
- Binary diffs avoided unless essential; explain any vendored code.

## Monorepos
- If working under a subpackage, prefer a local `AGENTS.md` with overrides (nearest wins).

## Security
- Treat `.env*` as sensitive. Use redaction in logs. Never echo secrets.

## When in doubt
- Default to **ask for acceptance criteria** or run **TASK_TEMPLATES.md → "Clarify & Scope"**.
