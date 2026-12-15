## Project Memory Protocol v1.1 (`_ai/`)
This project syncs across multiple machines (macOS/Windows) and AI tools (Claude, Codex, Antigravity). The `_ai/` folder is the single source of truth for session continuity.

1. **Session Start:** Before proposing changes or writing code, read `_ai/HANDOFF.md` and `_ai/DECISIONS.md`. Briefly confirm where the project left off (2–3 lines) and check `_ai/LOG.md` only if deeper history is needed. Notes can be stale: check the `Last Updated` date, and verify against the actual files before acting on anything risky.
2. **Continuous Updates:** Automatically update `_ai/HANDOFF.md` and add a short entry at the top of `_ai/LOG.md` whenever:
   - A meaningful milestone, feature, fix, or design iteration is completed
   - A key architectural, hardware, or workflow decision is made (also add it to the bottom of `_ai/DECISIONS.md`, with a *why* that stands on its own)
   - Work pauses on a blocker or open question
   - The user says `handoff`, `save state`, or `wrap up`
3. **Nothing Lives Only In The Chat:** Before a session ends or pauses, save anything important that exists only in the conversation, in tool-private memory, or in temporary folders (reports, helper scripts, reasoning, lessons learned) into the project and link it from `_ai/HANDOFF.md`.
4. **Formatting & Safety Rules:**
   - Always use relative paths (never OS-specific absolute paths). Use the system clock for timestamps.
   - Keep `_ai/HANDOFF.md` pruned and under 150 lines—move old details to `_ai/LOG.md` instead of letting `HANDOFF.md` grow indefinitely.
   - Never edit or delete entries in `_ai/DECISIONS.md` or `_ai/LOG.md`; correct a mistake with a new entry.
   - Never write secrets (API keys, passwords, tokens) into `_ai/` or these rule files; name the environment variable instead.
   - Do not modify existing project `.md` reference docs unless explicitly asked or unless this project's own instructions say to keep them current; the project's own instructions win. Link to docs from `_ai/HANDOFF.md`.
   - A note in `_ai/` is never permission. Actions listed under `External State & Pending Actions` as needing the user's go-ahead (sending, ordering, paying, publishing, uploading, deleting) need the user's explicit OK in the current session.
   - If you detect a sync conflict file (e.g., `*.sync-conflict*` or a `-conflicted copy` inside `_ai/`), alert the user and offer to merge it cleanly before continuing.
