# HANDOFF

Protocol version: 1.1

> This file is tracked in a **public** GitHub repo. Never name the user's own models here: no part, assembly, vendor or folder names. Those details go in `_ai/private/`, which git ignores and OneDrive syncs.

## Project Goal & Overview

CAD Convert is a Windows converter. It moves Autodesk Inventor parts (`.ipt`) and assemblies (`.iam`) into FreeCAD and SolidCraft, keeping the design history (parameters, sketches, features, joints), not just the shape.
- It reads the Inventor files directly, byte by byte, with no Inventor needed.
- It then rebuilds each model by driving the target program's own engine.
- Every result is checked against the exact solid Inventor stored in the file.

## Current Status

State as of 2026-11-06 (reconstructed from the git log and notes; nothing has changed since then).

- **Reader:** done. Every feature class used by the user's real project decodes and is checked against Inventor's API (record: `docs/inventor-format-notes.md`, local only). Not decoded: rational splines, rotated text, a few loft and corner options.
- **FreeCAD output:**
  - Real parts: 125 of 139 match Inventor (parts with a solid only).
  - Test library: 195 of 196 match. The miss is sweep-twist: Inventor's own faces sit 0.0009 mm off a true twist.
  - Assemblies carry their joints.
  - Standalone app (`tools/convert/CadConvert.cs`) with a trimmed FreeCAD; release v0.2.0 is on GitHub.
- **SolidCraft output (0.30.1):**
  - In the quick test, 63 of 139 real parts rebuild with history and match; the test library gives 147 of 196.
  - The rest come over as Inventor's exact solid.
  - The user's whole real project was converted on 2026-11-05. Of 131 parts with a solid: 58 with history, 65 as an exact solid, 8 flagged. All 30 assemblies came over, with 288 of 341 joints carried.
- **SolidCraft limits found:** booleans fail across a cone's side, even on SolidCraft's own cone; there's a kernel panic on some imported bodies; degenerate tori are dropped on import (worked around); a plain sphere won't import.
- **In progress:** nothing. The work stopped after the conversion and the cone bug report.

## Last Updated

2026-12-14 20:54 (local time, UTC−6). Claude (Claude Code, Opus 5.5). Set up this `_ai/` memory from `session_handoff_setup_v1.1.md` and moved the session's private notes into `_ai/private/`. No code changed.

## Active Blockers / Open Questions

- **SolidCraft booleans across a cone's side fail** in 0.30.1. This blocks editing imported solids that have countersinks, tapers or pointed chamfers. It needs a fix from SolidCraft's developers.
- **SolidCraft fillet refusals** ("blend larger than neighbouring faces", about 45 features) are the main gap to more history rebuilds in SolidCraft.
- **Kernel panic on booleans** ("tolerance must be no less than 1e-6") on some imported bodies; the cause isn't pinned down yet.
- **The standalone package hasn't been tried on a second PC.**

## Exact Next Steps

1. Ask the user what comes next. Their design work has moved to a separate private workspace (see `_ai/private/PROJECT-STATE.md`), so converter work may wait.
2. If they continue with the SolidCraft converter: apply the degenerate-torus repair to STEPs inserted during rebuilds (imported bodies, lofts), as well as to the fallback import.
3. Pin down the "tolerance" panic, starting with the smallest imported fastener that triggers it.
4. Once SolidCraft fixes the cone boolean, re-run the random-cut survey to see whether imported solids become editable.

## External State & Pending Actions

- **GitHub:** public repo `CNCaddict/CAD-Convert` (MIT). `main` is pushed and matches the local copy (a3cbe9f).
  - Releases v0.1.0 and v0.2.0 are published.
  - Commits from before a 2026-11-03 history rewrite can still be reached by their SHA; the user chose to leave them.
  - **Needs the user's go-ahead:** any commit, push, release, or anything published that isn't code.
- **SolidCraft bug report (cone booleans):** drafted at `work/solidcraft-bug-report/bug-report.md` on 2026-11-06. The user said they would send it to the team themselves; whether it was sent isn't recorded. **Never post it or anything else to SolidCraft without the user's OK.**
- **Standalone package:** built at `%USERPROFILE%\CAD Convert` and zipped, outside OneDrive.
- **The user's private design workspace:** a separate folder with its own `CLAUDE.md`. See `_ai/private/PROJECT-STATE.md`.

## Standing Rules

- **Nothing about the user's own models goes on GitHub** ("those are mine"): no part, assembly, vendor or folder names, in docs, code comments or `_ai/` tracked files. Write "a real part" instead. The only model files on GitHub are the generated test parts in `corpus/generated`.
- **Before every commit,** search the tracked text for model names, the user's name and email. Run `tools/scrub_corpus.py` after every `invre gen`.
- **Ask before** any git commit, push or release, and before publishing anything new that isn't code. Commit messages end with `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.
- **Evidence, not assurances:** never claim a part converts without the comparison against Inventor's stored solid. Look at results in the program's real window where it matters. The user is new to CAD formats: explain plainly and show real results.
- **Counts:** report match counts over parts with a solid only. That is 196 in the test library and 139 real parts. Recheck the totals if parts are added.
- **Test library first:** check a fix with `tools/freecad/case_test.py corpus/generated <work>` (about 2 minutes) before a full real-part run. Make the smallest test part that shows a real part's problem.
- **Drive Inventor gently:**
  - Run `invre status` before each call, and use one file per process with a 120 s timeout and a pause between files.
  - Never call `Documents.CloseAll` or `ReleaseReference`.
  - If Inventor is closed, ask the user to open it; it needs a sign-in on screen.
  - Ask before opening any real assembly.
- **Never edit `tools/freecad` or `tools/solidcraft` scripts while a test run is going.** Each part loads the scripts fresh.
- **Keep the README current:** update its status table and "what it carries" each round. That is the one existing doc the user asked to keep up to date.

## Machine Setup

- **Windows 11.** Use PowerShell for paths with non-ASCII characters, because Git Bash garbles them. PowerShell scripts can't run with `-ExecutionPolicy Bypass` here, so analysis tools go into `invre` (C#).
- **No standalone Python:** use FreeCAD's (`<FreeCAD>\bin\python.exe`, with that `bin` folder added to `sys.path`).
- **No .NET SDK:** `tools\build.cmd` compiles C# 5 with Windows' own `csc.exe` (.NET Framework) into `tools\bin` (ignored). Zstandard comes from a `zstd.dll` (KiCad's on this machine); see `tools\build.cmd`.
- **FreeCAD 1.1 portable** under `%LOCALAPPDATA%\CADConvert\FreeCAD_*`, outside OneDrive. Override with `CADCONVERT_FREECAD_DIR`. An installed FreeCAD 1.1 under Program Files also exists.
- **SolidCraft 0.30.1** in `C:\Program Files\SolidCraft` (`solidcraft-cli`). Override with `CADCONVERT_SOLIDCRAFT`. Its MCP server is configured at user level in Claude Code.
- **Autodesk Inventor 2026.1:** only for generating test parts and truth files, not for converting. The user must open it first, because the licence needs its window.
- **Git** in `C:\Program Files\Git\cmd`. **GitHub CLI** (`gh`) via winget, signed in as the repo owner. Set `GIT_TERMINAL_PROMPT=0` so a push fails fast instead of hanging.
- **Environment variables** (all optional): `CADCONVERT_FREECAD_DIR`, `CADCONVERT_SOLIDCRAFT`, `CADCONVERT_REUSE_PARTS`, `CADCONVERT_SOLIDCRAFT_RESCUE`, `CADCONVERT_PART_SECONDS`, `CADCONVERT_NO_JOINTS`, `CADCONVERT_REBUILD_ONLY`, `CADCONVERT_SOLID_ONLY`. The rest (`CADCONVERT_MODEL`, `_STEP`, `_OUT`, `_REPORT` and so on) are set internally between the tools.
- **The user's real Inventor project** is in a folder outside this repo; see `_ai/private/PROJECT-STATE.md`. It is read-only test data.

## Reference Docs

- `README.md`: the public overview, what it carries, and its status table.
- `docs/converter-notes.md` (local only, ignored): the converter's working record, with every round's numbers, traps and limits found, including SolidCraft's cutting limits (its last section).
- `docs/inventor-format-notes.md` (local only): the record of the Inventor file format decoding.
- `docs/loose-sketches.md` (local only): under-constrained sketches in the real project, ranked.
- `LICENSE`: MIT.
- `_ai/private/PROJECT-STATE.md` (local only): real-project specifics, locations, flagged parts and pending items with names.
- `_ai/private/memory/` (local only): copies of the assistant's private memory notes up to 2026-11-06. They contain the full history and the user's words behind the standing rules.

## Key Files & Artifacts

- `tools/invre/`: the C# reader and command-line tool (`invre convert`, `invre solidcraft`, `invre gen`, `invre status`, …).
- `tools/convert/CadConvert.cs`: the Windows app.
- `tools/freecad/`: the FreeCAD writer (`build_model.py`, `build_assembly.py`, `rounds.py`), plus `case_test.py` and `quick_test.py` with `cases_baseline.json`.
- `tools/solidcraft/`: the SolidCraft writer (`build_script.py`, `build_part.py`, `build_assembly.py`) and `quick_test.py`.
- `tools/build.cmd`, `tools/package.cmd`, `tools/engine_keep.txt`, `tools/engine_copy.py`: the build and the standalone package.
- `tools/scrub_corpus.py`: strips the Windows user name from generated test parts.
- `corpus/generated/`: the generated Inventor test parts (public). `corpus/truth/`: Inventor API truth for real parts (local only).
- `work/` (ignored): conversion outputs, including the 2026-11-05 SolidCraft run and `work/solidcraft-bug-report/`.
