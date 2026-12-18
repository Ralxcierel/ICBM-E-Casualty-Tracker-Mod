# PROGRESS

## Current phase
**Phase 2 plan written: `PHASE2_PLAN.md`, AWAITING the developer's approval (2026-12-18).** No Phase 2 code yet. Phase 1 was signed off on 2026-12-18. The probe file and probe globals are still installed; removing them is plan step 2.1.

Open items in the plan, for the developer: D8 (group state variants by hand vs PRINCIPAL_TYPE, and whether to run probe P8), D9 (building list = Ground/Naval types with no Speed line, 25 types), D10 (test display replaces the heartbeat), A1-A5, Q1 (filter captures in Phase 2 if they fire Destroyed?), Q2 (FEASIBILITY.md summary says captures count, CLAUDE.md D7 says ignored; fix the memo?), Q3 (is there a plain skirmish mode besides Blitz/Conquest/Standoff?).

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

## Probe results so far (2026-12-18, Conquest game on Atomic Earth)
- Loads and runs: the heartbeat and P1 messages show in-game.
- **P1 PASS:** `TYPE()` names a just-destroyed unit (e.g. "Army_Division"). State variants such as entrenched armies have their own type names and need grouping. Candidate: `PRINCIPAL_TYPE()` (ch17, docs only).
- **P6 partial:** Conquest PASS. Standoff and plain skirmish not yet confirmed.
- **Save files expose script state:** `SAVES/<slot>/world.txt` holds each faction's triggers and global values (e.g. `1 int CT_ProbeLosses = 6`). Claude can read probe state from saves; message text is on screen only.
- Every docs-only construct (Launched capture, custom-event capture, throw with two PARMs) parsed; the save shows them rebuilt.
- P3: 4 AI factions have fired their send trigger. Whether the player received the values has to be confirmed on screen.
- P2, P4 (reload), P5: pending.
- **Probes now store their results in globals** (2 review rounds, no blockers). Read them in the player faction's block (`Active true AI false`) of `SAVES/<slot>/world.txt`. Saves from earlier builds will probably not load; use new games.
- **Results from SAVE1/SAVE2 (Conquest):**
  - P1 PASS: type names.
  - P2 PASS: missile definition name, e.g. "500kt nuke_heavy" (Units/Missile_defs.txt:1959).
  - P3 PASS: 7 of 7 and 9 of 9 AI senders. Faction IDs follow the map's Player order, 0 = North America.
  - P5: losing territory dropped POPULATION 110.7M to 68.3M, but ORIGINAL_POPULATION only to 106.7M. Use ORIGINAL_POPULATION for deaths (D6).
  - P6: Conquest PASS.
  - `Army_Entrenched` is the LowState of `Army_Division` (Units.txt:5659, 5758). Test PRINCIPAL_TYPE() for grouping in Phase 2.
- **BUG: saves with stored text fail to load** ("unterminated string"). Leading hypothesis (independent review): saved string values longer than ~128 characters can't be read back; the failing values are 318 and 146 characters, and values up to ~101 loaded. A first guess (";"/":" separators) was probably wrong and has been reverted. **Pending test:** the developer loads SAVES/AUTO1 (strings with ";" and ":", longest 111 characters). If it loads, the cause is length. Design constraint for Phase 2+: keep saved strings short, or use ints.
- **AUTO1 test (2026-12-18):** got past saved strings containing ";" and ":" (punctuation is fine; length is the likely limit). It then failed with "variable PLAYER not defined" at a `FOR PLAYER` line written directly after an AI faction's waiting trigger (`ON DESTROYED ... EXECUTE "CT_P3Send" (...)`). The loader most likely reads it as `EXECUTE ... FOR PLAYER`.
  - No vanilla save has a waiting trigger directly before a FOR switch; ours do whenever an AI's P3 trigger hasn't fired.
  - Vanilla saves never contain a non-empty FOR BOTH section, so how the saver writes one is unknown.
  - **Architecture impact (Phase 2):** every faction needs waiting triggers all game, so the faction-file layout must be proven to survive save/load. A [DECISION] is pending with the developer.
- **P7 build review:** no blockers. Unknown: how the game writes a non-empty FOR BOTH section into a save; triggers could be filed under the wrong section, so counters stop after a reload. The test checks this.
  - Known limit: another mod whose SetCommonAIEvents() leaves waiting triggers (e.g. SHADOW GOVERNMENT) would recreate the save bug.
  - `Destroyed anything` also counts radars and other non-combat units; filter in Phase 2.
- **P7 build results (SAVE1/2 Conquest, SAVE3/4 Standoff; 2 and 4 are reloads of 1 and 3):** loaded with no errors.
  - **P7 PASS:** the game writes a non-empty FOR BOTH section, and in every faction our triggers sit under FOR BOTH after a save. All 10 factions' counters kept rising after a reload (e.g. Central America 65 to 98 losses; minutes 28 to 37).
  - **PlayerID PASS:** messages showed only for the player.
  - **P4 PASS.**
  - **P6:** Conquest and Standoff PASS.
  - **P5:** POPULATION follows territory both ways (Central/South Asia 226.6M POPULATION vs 218.8M ORIGINAL after gaining land; Asia Pacific 154.8M vs 162.7M after losing land). ORIGINAL_POPULATION moves only with deaths in a faction's starting territory, including regions now held by someone else. **Use ORIGINAL_POPULATION (vs INITIAL_ORIGINAL_POPULATION) for population lost.**
  - Message popups: closing one is fine; the next minute shows a new one.
- **Rules learned for Phase 2+:**
  1. Define blocks above their callers.
  2. Register every trigger from the last section (FOR BOTH).
  3. Never save text values longer than ~100 characters.
  4. Gate player-facing messages with SelfID==PlayerID.
- Phase 4 note: use `STAT("INITIAL_POPULATION")` / `INITIAL_ORIGINAL_POPULATION` as the baseline (Scenario/LIB/Common.txt:2,6), not first-minute samples.

## Open items
- [DECISION] Live display vs end-of-war summary: still open, needed by Phase 6.
- Save risk: a save made with the probes may keep triggers that call CT_ probe blocks. Removing the probes file could break such saves. Use throwaway games.
- Multiplayer: a `Message` reaches every screen. Out of scope (single-player first).

## Next step
Developer reviews `PHASE2_PLAN.md` and answers D8-D10 and Q1-Q3. After approval: step 2.1 (remove probes), then 2.2 (P8, if approved), then 2.3 (per-type counters), each with the review loop and a test checklist.
