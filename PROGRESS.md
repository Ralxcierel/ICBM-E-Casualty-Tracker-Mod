# PROGRESS

## Current phase
Phase 1 (Skeleton + probes P1-P6): **implemented and reviewed (2 rounds, no blockers), awaiting the developer's in-game test.** Not done until the developer reports results.

## Done
- Workspace set up: `CLAUDE.md` committed with the developer's scope answers:
  - one counter per unit type, building type and warhead type
  - population losses tracked as well (Phase 4)
- `FEASIBILITY.md` written. It went through 3 independent review rounds (the workflow's cap):
  - Round 1: fixed wrong citations, and added the Blitz-mode gap, timer syntax, fallbacks for `TYPE()`, and the capture question.
  - Round 2: fixed one line number and some tags, and added the warhead fallback, D7 and the question map.
  - Round 3: fixed the overstated `Launched` confidence, the class-bucket `OF` caveat and one wording issue. These last fixes were not re-reviewed (cap reached).

## Key findings
- Feasible with event scripts. The recommended hook is to override the per-faction files in `Maps/<map>.virtual/Events/`.
- Blitz mode loads no faction scripts, so it's not supported by this approach.
- `GetFactionCasualties` counts population, not units.
- Biggest risk: whether `TYPE()` works on a just-destroyed unit (probe P1).

## Phase 1 files
- `info.txt`
- `Maps/EarthRRUltraV3.virtual/Events/<10 factions>.txt`: originals plus the CT_ global, USEs and calls
- `Maps/Events/CasualtyTracker.txt`: heartbeat
- `Maps/Events/CasualtyTracker_Probes.txt`: TEMPORARY; remove after the probes, along with the lines marked TEMPORARY in the faction files

Review history:
- Round 1: no blockers. Capped P1 messages at 20 (open messages append into one box) and removed a `|` from the message text.
- Round 2: no blockers. Added a comment marking the heartbeat text as temporary.
- **First in-game test (2026-12-18) failed to load:** blocks were called from `on` lines before they were defined (ch15: "A call to a block not read yet stops the loading"). Fixed by reordering; a third review found no other blockers. The "Unit Type not found MPA" crash came from the game falling back to the SAVES/AUTO1 autosave, which needs the now-disabled MPA mod. Conquest was confirmed to load the faction files.
- Conquest and Standoff are now required modes (developer, 2026-12-18).

## Open items
- [DECISION] Live display vs end-of-war summary: still open, needed by Phase 6.
- Save risk: a save made with the probes may keep triggers that call CT_ probe blocks. Removing the probes file could break such saves. Use throwaway games.
- Multiplayer: a `Message` reaches every screen. Out of scope (single-player first).

## Next step
Developer runs the Phase 1 test checklist and reports P1-P6 results. Phase 2 design depends on P1 (TYPE() on a destroyed unit).