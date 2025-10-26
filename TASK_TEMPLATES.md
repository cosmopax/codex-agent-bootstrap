# TASK_TEMPLATES.md — Reusable Patterns

## Clarify & Scope
- Output: brief Q&A checklist; list files to touch; propose minimal acceptance tests.

## Bug-fix
- Steps: reproduce → failing test → minimal patch → green tests → PR summary incl. root cause.

## Feature
- Steps: define acceptance tests → implement → docs → tests → PR; ensure backward compatibility.

## Refactor
- Guard: zero behaviour change; prove via unchanged tests; micro-commits; benchmark if perf-critical.

## Migration
- Add compat layer; dual-write if needed; remove flags only after stability window; document rollback.

## CI broken
- Reproduce locally; fix config; pin versions; add regression tests for the CI failure mode.
