# LOG

Add-only session history, newest at the top. Past entries are never edited or removed.

## [2026-12-14 20:54] — [Tool: Claude]
- Set up the project memory from `session_handoff_setup_v1.1.md`, now at the project root: `_ai/HANDOFF.md`, `_ai/DECISIONS.md`, `_ai/LOG.md`.
- Added `_ai/private/` (git-ignored) with `PROJECT-STATE.md` and copies of the assistant's private memory notes, so nothing lives only in Claude's own memory folder.
- Added `_ai/private/` to `.gitignore`. Added the Project Memory Protocol block to `CLAUDE.md`, `AGENTS.md` and `.agent/rules/memory.md`, all newly created.
- No code changed and nothing was committed. Existing docs were checked by checksum and are unchanged.
- Caveat: the helper scripts from the 2026-11-05/06 sessions (cut survey, torus test scripts) were in a temp folder that has since been cleaned. Their results are written up in `docs/converter-notes.md` (local).

## [2026-10-27 → 2026-11-06] — [Tool: Claude] (reconstructed)
- 10-27 to 10-30: decoded the Inventor format (parameters, sketches, every feature class, B-rep naming, assemblies, constraints), each checked against Inventor's API.
- 10-30 to 11-05: built the FreeCAD converter and the standalone app. Real parts reached 125 of 139 and the test library 195 of 196. Releases v0.1.0 (11-03) and v0.2.0 (11-05).
- 11-05: built out the SolidCraft converter (63 of 139 rebuild with history in the quick test), and converted the user's whole real project to SolidCraft.
- 11-05/06: degenerate-torus repair (d81802c) and body names for repaired parts (a3cbe9f), both pushed. Found SolidCraft's cone boolean bug and drafted a report (`work/solidcraft-bug-report/`).
- Full details: `docs/converter-notes.md` (local) and `git log`.
