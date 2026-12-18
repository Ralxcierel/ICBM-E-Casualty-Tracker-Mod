# PROGRESS

## Current phase
**Phase 2, step 2.2 (temporary probe P8) TESTED (2026-12-18): PASS, on a sample of one.** Steps 2.1 and 2.2 done. P8 is still installed; removing it comes before step 2.3, on the developer's go-ahead. Plan: `PHASE2_PLAN.md`, approved as written (D8-D10 recorded in CLAUDE.md).

- Step 2.2 added `Maps/Events/CasualtyTracker_P8.txt` plus, in all 10 faction files, the TEMPORARY globals CT_P8Seen/CT_P8Hit, a USE line and a `CT_P8Setup()` call under FOR BOTH. PASS if CT_P8Hit == CT_P8Seen > 0 in the save. 0/0 is inconclusive (no entrenched/mobile army was lost). Self-review plus 1 independent review round: no bugs; added two citation comments.
- Saves made with P8 installed will not load once P8 is removed (throwaway games).
- **P8 result (SAVE1 Conquest, SAVE2 = SAVE1 reloaded, both load):** `PRINCIPAL_TYPE(unit)` as a function parses (no load error). North America: CT_P8Seen = 1, CT_P8Hit = 1 (PASS). The other 9 factions: 0/0. SAVE2 holds the same values.
  - Save format note: a zero int is written as `1 int CT_P8Seen` with no `= 0`.
  - The developer saw plenty of army losses on all sides, "including moving and entrenched armies", yet only 1 loss was an `Army_Entrenched`/`Army_Mobile_Mode` type. Likely reason [ASSUMPTION]: an army that is simply moving is in its normal `Army_Division` state (Speed 30, Units.txt:5508); `Army_Mobile_Mode` is a separate mobilized state, and entrenching takes 60 s standing still (Units.txt:5660). The 2.3 counters group all three into Army_Division either way (D8), so this doesn't change the design.
  - D8 stands: ship hand grouping (a). `PRINCIPAL_TYPE()` is available for a later switch (b), with only one data point behind it.
- Step 2.1 removed `Maps/Events/CasualtyTracker_Probes.txt`, its USE line, the 6 probe globals and the `CT_ProbesAll()` call from all 10 faction files (still byte-identical). Two comments were reworded (the ~100-character save limit note; "probe P7 confirmed" PlayerID). Self-review plus 1 independent review round: no bugs.
- **Step 2.1 test (SAVE1 new Conquest game, SAVE2 = SAVE1 reloaded):** no errors; the "running" message shows each minute. Both saves have no probe lines or CT_ globals, and the CT_Heartbeat trigger sits under FOR BOTH in all 10 factions.
- **Saves made with the Phase 1 build will no longer load** (they USE the deleted probe file). Use new games.
- Q1-Q3 answered: filter captures in Phase 2 if they fire Destroyed (filter method becomes its own [DECISION], step 2.4); FEASIBILITY.md captures line corrected; the game has only Blitz, Standoff and Conquest, so P6 is closed.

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
- `Maps/Events/CasualtyTracker_Probes.txt`: TEMPORARY; removed in Phase 2 step 2.1 (2026-12-18)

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
On the developer's go-ahead: remove P8 (its file, USE line, 2 globals, setup call), then step 2.3 (per-type counters, test display), with the review loop and the test checklist in PHASE2_PLAN.md section 5.
