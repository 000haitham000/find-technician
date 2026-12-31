# CLAUDE.md

Backend for "متعرفش فني" — a customer ↔ technician home-services marketplace. Currently in design/discussion phase; no code yet.

Always load the current project context first:

@CONTEXT.md

Reference documents (read when the discussion touches the DB design):
- `DATABASE_DESIGN.md` — original DB spec (baseline, not binding).
- `docs/DATABASE_DESIGN_AR_translation.md` — English translation + review of the Arabic `.docx`.

Rules:
- `CONTEXT.md` is the source of truth for agreed decisions; it overrides the original design docs.
- At the end of a session (or when a decision is made), update `CONTEXT.md`: move resolved open items into Decisions and record new open items.
- Keep responses concise. Propose; don't silently treat assumptions as decisions.
