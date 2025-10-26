# SECURITY_NOTES.md — Safety, Secrets, Dependencies

- Never print secrets/tokens; redact in logs.
- Treat `.env`, `.env.*`, and secret managers as sensitive.
- Pin dependencies; prefer trusted registries only.
- For web tasks: restrict network; only enable when tests require it.
- If a change increases attack surface, document threat model delta.
