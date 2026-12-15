# Session Handoff & Local Memory Setup

**Version 1.1 · 2026-12-14** · file name `session_handoff_setup_v1.1.md` (changelog at the bottom)

The file name carries the version number: keep it when you copy the file, so any copy says which version it is.

> **How to use this file:** Drop it (`session_handoff_setup_v1.1.md`) into the top level of any project folder, then tell your AI assistant (Claude, ChatGPT/Codex, or Antigravity):
> **"Read and execute `session_handoff_setup_v1.1.md`."**
>
> **Every session after that:** start with *"Read `_ai/HANDOFF.md` and continue."* End with *"handoff"*.
> **To upgrade a project** set up with an older version: drop the newer file in beside the old one and give the same instruction with the new file name.

## Instructions for the AI Assistant

Set up a local, cross-machine, cross-tool project memory system in this workspace so I can resume work from any computer (macOS/Windows), in any session, using Claude, ChatGPT/Codex, or Antigravity. The test of success: a brand-new session that has never seen this conversation can continue the work from the project folder alone.

### Ground Rules (Read First)

* **Project root** is the folder that contains this file. If your working directory is a different folder, say so, and do all of the work below in the folder that contains this file.

* **Do NOT edit, move, rename, or delete** existing `.md` files or notes anywhere in this project (including `README.md`, `/docs/`, or personal note folders). Treat existing documentation as read-only reference material. Two exceptions:
  * the three rule files in Step 4, which are only ever appended to (or have an older copy of this protocol's own block replaced);
  * documents that the project's *own* instructions tell assistants to keep up to date (for example a `CLAUDE.md` that says "keep the requirements doc current"). **Existing project instructions win over this file.** If they conflict with anything here, tell me, follow the project's instruction, and record the resolution in `_ai/DECISIONS.md`.

* **Link, don't duplicate:** list existing docs under `Reference Docs` in `_ai/HANDOFF.md` with a 1-line description each. Do not copy their contents into `_ai/`.

* **No secrets, ever:** never write API keys, passwords, tokens, or the contents of key files into `_ai/` or the rule files. Name the environment variable or say where I keep the secret. Keep personal data (emails, account numbers) to what is needed to resume work.

* **Relative paths only** inside `_ai/`. Machine-specific locations go in the `Machine Setup` section, written with environment variables (`%USERPROFILE%`, `$HOME`) where possible.

* **Use the real clock:** read the current date and time from the system; never estimate a timestamp. Mark anything you reconstruct from history as `(reconstructed)`.

* **Already set up?** If an `_ai/` folder exists, read the protocol version at the top of `_ai/HANDOFF.md` (no version line means 1.0).
  * Same version as this file: stop and ask me before changing anything inside it.
  * Older version: tell me what the upgrade would change (new sections, new rule block), wait for my OK, then upgrade in place. Never rewrite or shorten `_ai/DECISIONS.md` or `_ai/LOG.md`.
  * A project keeps one copy of this setup file. As part of an upgrade I have approved, remove older copies from the project root (`session_handoff_setup*.md` in any letter case, including an unversioned one) and say that you did. This is the only deletion this procedure allows.

* **Prove you changed nothing else:** before you create or change any file, record a checksum of every existing `.md` file. Compare again at the end and report the result.

### Step 1: Inspect the Workspace

Before writing anything: list the existing docs and notes, work out what kind of project this is and where it stands, and check whether the folder is a git repository (if so, `_ai/` should be committed: confirm that `.gitignore` does not exclude it) or sits in a cloud-sync folder (OneDrive, iCloud, Dropbox).

### Step 2: Create the `_ai/` Memory Directory

Create three plain-text files inside a visible `_ai/` folder and fill them with a baseline from what is in the project now.

1. **`_ai/HANDOFF.md`** — current state only (under 150 lines, overwritten in place). First line after the title: `Protocol version: 1.1`. Sections, in this order:

   * **Project Goal & Overview** (2–3 lines)

   * **Current Status** (what works, what is in progress)

   * **Last Updated** (`YYYY-MM-DD HH:MM` from the system clock, tool used, brief summary)

   * **Active Blockers / Open Questions**

   * **Exact Next Steps** (numbered, actionable, 1–5 items)

   * **External State & Pending Actions** — anything outside this folder that the work depends on: orders, quotes, deployments, pull requests, messages awaiting a reply, accounts. Say what is out there, what is waiting, and which actions need my explicit go-ahead.

   * **Standing Rules** — my working preferences and constraints that any tool must follow (what to ask before doing, what never to do, how I like things done), quoted where you have my words. If none are known yet, say so.

   * **Machine Setup** — the programs, versions, environment-variable names, and external checkouts the project needs that are *not* in this folder, so a new machine can be prepared.

   * **Reference Docs** (relative paths to existing docs with a 1-line description each)

   * **Key Files & Artifacts** (relative paths only)

2. **`_ai/DECISIONS.md`** — add-only log of important engineering, design, hardware, CAD, or architecture choices, oldest first, new entries at the bottom:

   * Format: `### [YYYY-MM-DD] Decision Title` → **Choice**, **Why**, **Alternatives Rejected**.

   * The **Why** must stand on its own: someone who never saw this conversation should understand it. Where the full reasoning lives in a project doc, name the doc and section.

3. **`_ai/LOG.md`** — add-only session history, **newest entry at the top**; past entries are never edited or removed:

   * Format: `## [YYYY-MM-DD HH:MM] — [Tool: Claude/Codex/Antigravity]` followed by 3–6 concise bullets covering what changed, files touched (relative paths), and any caveats.

### Step 3: Portability Audit

Make sure the project does not depend on this conversation or this machine. Report what you find; do not skip this step because the project "looks documented".

1. **Session-only knowledge.** Look for anything important that exists only in this conversation, in your tool's private memory, or in temporary folders: review reports, analysis results, helper scripts, drafts, lessons learned, the reasoning behind decisions. Save what matters into the project as new files in a sensible place and link them from `_ai/HANDOFF.md`. Temporary folders get cleaned: if it is worth keeping, it belongs in the project.

2. **Reasoning check.** For each entry in `_ai/DECISIONS.md`, confirm the *why* is written somewhere in the project. If it only exists in the conversation, write it down.

3. **Hard-coded locations.** Search scripts and config files for absolute paths to this folder or to a user's home directory. List them. Ask me before changing code; text-only mentions (comments, example commands) can simply be listed.

4. **What stays behind.** Tell me plainly what will still exist only in the old session after this audit, and whether I am likely to need it.

### Step 4: Install Persistent Rules for All AI Tools

Create (or safely append to the bottom of, if the file already exists) the exact rule block below in all three locations:

* `CLAUDE.md` (project root)

* `AGENTS.md` (project root)

* `.agent/rules/memory.md`

If a file already exists, do **not** rewrite, reformat, or summarize its existing lines. If it already contains an older `## Project Memory Protocol` block, replace that block only. Show me the exact diff immediately after saving.

```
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
```

### Step 5: Confirm Completion

Once everything is created and updated:

1. Show me the initial `_ai/HANDOFF.md`.

2. Report the checksum comparison: which existing `.md` files changed (expected: only rule files that were appended to).

3. Tell me which of `CLAUDE.md`, `AGENTS.md`, `.agent/rules/memory.md` were created and which were appended to, with the diff.

4. Give me the portability audit: what you saved into the project, which hard-coded locations you found, and what still lives only in the old session.

5. List any conflict between this file and the project's own instructions, and how you resolved it or what you need me to decide.

## Changelog

* **1.1 (2026-12-14)** — after the first real use on a hardware project:
  * Added the **Portability Audit** step and the "nothing lives only in the chat" rule (review reports, helper scripts and tool know-how had been left in the session and in a temp folder that was later cleaned).
  * Added `External State & Pending Actions`, `Standing Rules` and `Machine Setup` sections to `HANDOFF.md`.
  * Existing project instructions now win over the read-only rule (the two had conflicted).
  * Added: no secrets, real-clock timestamps, checksum proof that existing notes are untouched, "a note is never permission", stale-notes check at session start.
  * Added a version line, an upgrade path for existing `_ai/` folders, and replacement of an older rule block.
  * The file name now carries the version (`session_handoff_setup_v1.1.md`); a project keeps one copy.
  * Clarified the logs: `DECISIONS.md` adds at the bottom, `LOG.md` at the top, and neither is edited afterwards.
* **1.0** — original, unversioned.
