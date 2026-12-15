# DECISIONS

Add-only log. Oldest first, new entries at the bottom; never edit past entries, correct them with a new one. Entries dated before 2026-12-14 were reconstructed from the assistant's notes and the git history. The full reasoning and numbers for most of them are in `docs/converter-notes.md` and `docs/inventor-format-notes.md` (local only).

### [2026-10-27] Decode the Inventor format natively (reconstructed)
**Choice:** Read `.ipt`/`.iam` files byte by byte with our own reader (`tools/invre`), and use Inventor's API only as a ground-truth oracle to check the decoding.
**Why:** The user wants their designs portable without depending on Autodesk software. A converter that needs Inventor running can't be standalone, and Inventor is unstable under automation (it crashed during a bulk run). Each decoded layer is checked against what Inventor's API reports for the same file, so the reader is evidence-based rather than guessed.
**Alternatives Rejected:** Driving Inventor's API to export (needs a licensed, running Inventor); STEP only (loses all history).

### [2026-10-30] Finish decoding before building the converter (reconstructed)
**Choice:** Close every decoding gap in the user's real project, each with an independent cross-check, before starting the converter. Decoding was declared far enough on 2026-10-30.
**Why:** A converter built on partly decoded data has to guess, for example which edge a fillet sits on, and wrong guesses produce plausible but wrong models. The user prefers verified evidence over speed.
**Alternatives Rejected:** Starting the converter early and decoding as gaps showed up.

### [2026-10-30] FreeCAD first, rebuilt by driving its own engine (reconstructed)
**Choice:** The reader writes a neutral model (`.model.json`); each target writer rebuilds it by driving that program's own engine (FreeCAD via `FreeCADCmd` and Python; SolidCraft via `solidcraft-cli` command scripts and MCP). Never write a target's file format directly. FreeCAD was the first target, at the user's request.
**Why:** The target's engine makes a native, editable model and handles its own file format. SolidCraft's `.sc` format number changes almost every release and only moves forward, so files written by hand would break. FreeCAD is open, scriptable and widely used.
**Alternatives Rejected:** Writing `.FCStd`/`.sc` files directly; converting to SolidCraft through FreeCAD (its FCStd import brings geometry only).

### [2026-10-31] Always check against Inventor's stored solid, and fall back to it (reconstructed)
**Choice:** Every rebuilt part is compared with the exact solid stored in the Inventor file: volume, every surface, and sampled points. Where the rebuild falls short, Inventor's solid goes in too and is what shows, with the history beside it; a part is flagged if even that is wrong.
**Why:** A rebuild can be valid but wrong (one part once came out at 3× Inventor's volume). The user must always get the right shape, and every claim of a match needs proof.
**Alternatives Rejected:** Trusting the rebuild when the target reports it valid.

### [2026-10-31] Standalone app with a trimmed FreeCAD inside (reconstructed)
**Choice:** Package the app with its own FreeCAD, cut down to the DLLs and modules actually loaded (`tools/engine_keep.txt`): about 350 MB, 140 MB zipped. The display pass runs offscreen with a private FreeCAD profile.
**Why:** The user said "the converter should be standalone": having to install FreeCAD, or close one already open, was wrong. A full portable FreeCAD was 1.2 GB, which the user found too big.
**Alternatives Rejected:** Requiring an installed FreeCAD; shipping the full 1.2 GB engine.

### [2026-10-31] Carry joints only where they match (reconstructed)
**Choice:** Translate an Inventor constraint or joint into a target joint only where an exact equivalent exists. Otherwise leave it out, with the parts placed where Inventor put them.
**Why:** The user asked for this. A wrong joint moves parts away from the designed position, while a missing one only loses a degree of freedom. Nothing moved in any converted assembly.
**Alternatives Rejected:** Approximating every constraint.

### [2026-11-03] Test with a library of small generated parts first (reconstructed)
**Choice:** Generate small Inventor test parts, one per feature variant (`invre gen`, stored in `corpus/generated`), and check every fix against them with `tools/freecad/case_test.py` (about 2 minutes) before running the real parts.
**Why:** Debugging large real parts and waiting for 10-minute full runs made each fix slow. The library found gaps the real parts hadn't pointed to and disproved a wrong theory within minutes. The user suggested it.
**Alternatives Rejected:** Fixing only against the real project's parts.

### [2026-11-03] Public repo, private models (reconstructed)
**Choice:** Publish the code on GitHub (`CNCaddict/CAD-Convert`, MIT). Keep the user's own models, the notes that name them, and Inventor truth for them off GitHub, through `.gitignore`. Only the generated test parts are published, scrubbed of the Windows user name.
**Why:** The user wants the project shared but said of their own designs: "those are mine". Their part, assembly, vendor and folder names aren't relevant to others.
**Alternatives Rejected:** A private repo; publishing real parts as test data.

### [2026-11-05] Count only parts that have a solid (reconstructed)
**Choice:** Report match counts over parts that can match: 196 in the test library and 139 real parts. Sketch-only parts and parts with no solid are left out.
**Why:** The user said comparing against all parts, including ones with nothing to compare, is "apples to oranges".
**Alternatives Rejected:** Counting every file.

### [2026-11-05] SolidCraft converter before more FreeCAD work (reconstructed)
**Choice:** Build out the SolidCraft output (imported bodies, native sheet metal, shells, lofts, sweeps), and park FreeCAD's remaining round and chamfer refusals.
**Why:** The user wants to design in SolidCraft through its MCP tools. FreeCAD's remaining misses were mostly under 0.3% and gave diminishing returns.
**Alternatives Rejected:** Finishing FreeCAD first.

### [2026-11-05] Bring Inventor's degenerate tori into SolidCraft as splines (reconstructed)
**Choice:** Before importing Inventor's solid, replace faces on a torus whose tube is wider than its ring with spline faces, re-sew, and keep any enclosed voids. Accept the result only if it is valid and within 0.01% of the original volume (`build_part.without_degenerate_tori`).
**Why:** SolidCraft 0.30.1 drops those faces on import and leaves the body open. As splines, the same shape reads back closed, within 0.25% on real parts.
**Alternatives Rejected:** Leaving those parts flagged; waiting for a SolidCraft fix.

### [2026-11-06] Don't add features onto imported solids in SolidCraft; rebuild them natively (reconstructed)
**Choice:** Advise rebuilding a part from SolidCraft features before editing it, rather than cutting or joining onto an imported solid.
**Why:** A random test cut failed on about 6 in 10 imported parts, against 1 in 35 natively rebuilt ones. The main cause is a SolidCraft 0.30.1 kernel bug: any boolean across a cone's side fails, even on its own `solid.cone`. A minimal reproduction is in `work/solidcraft-bug-report/`.
**Alternatives Rejected:** Editing imported solids directly, which was the earlier advice and is now withdrawn.

### [2026-12-14] Project memory in `_ai/`, tracked but scrubbed, with a private part
**Choice:** Keep `_ai/HANDOFF.md`, `DECISIONS.md` and `LOG.md` tracked in git, written without any names from the user's own models. Real-project specifics and copies of the assistant's private memory go in `_ai/private/`, which `.gitignore` excludes and OneDrive still syncs between machines.
**Why:** The setup protocol (`session_handoff_setup_v1.1.md`) wants `_ai/` committed, but this repo is public and the user's rule keeps their models off GitHub. The project's own rule wins (the protocol says so too). Splitting the folder keeps the tracked memory safe to publish, while a new session on any synced machine still gets everything.
**Alternatives Rejected:** Ignoring all of `_ai/`, which breaks the protocol's commit expectation and loses it from git history; putting real names in tracked files, which breaks the user's rule.
