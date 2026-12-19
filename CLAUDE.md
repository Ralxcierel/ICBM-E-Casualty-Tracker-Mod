# CLAUDE.md: CasualtyTracker (ICBM: Escalation mod)

> The global workflow in `~/.claude/CLAUDE.md` applies in full: walking-skeleton plan, phase-gated confirmation, review loops, PROGRESS.md.
> Nothing in this file loosens it. This file only adds project-specific context.

## Project

A mod for **ICBM: Escalation** that tracks the cost of a war while it lasts, per side:
- units lost, **one counter per unit type**
- buildings lost, **one counter per building type**
- nuclear warheads used, **one counter per warhead type**
- cities lost, as **their own category** (separate from units and buildings)
- population lost (may be hard to track; investigate in Phase 0)

The mod will be built on the game's **event script** system. It does not modify the engine. Whether that system can do everything the mod needs is still **unverified**. Phase 0 settles it.

A second mod (a near-future tech generation) comes later in its own repo. Do not start it here.

## Paths

| What | Where | Access |
|---|---|---|
| This repo / the mod | `Documents\My Games\ICBM-Escalation\MODS\CasualtyTrackerMod` | read/write |
| Game install (base data) | `C:\Program Files (x86)\Steam\steamapps\common\ICBM Escalation` | **read-only** |
| Mod load order | `Documents/My Games/ICBM-Escalation/mod_config.txt` | do not edit without asking |
| Workshop mods (examples) | `<Steam>/steamapps/workshop/content/2647680/` | read-only |

**Never write to the game install or Workshop folders.** Read them for reference only.

## Reference docs

Community modder's reference for v1.2.0: https://icbm-mod.com/
- **00** Basics: file format and how mods override files
- **09** Maps: where map event scripts live (`MAPS/<Map>.virtual/Events/`)
- **11** Campaigns and scenarios: worked event-script examples
- **15–18** Event scripts: language, events/actions, SELECT/functions, libraries
- **19** Making mods, step by step
- **10 / 21** Cheats build and Mod tool, for testing

The site is unofficial. When it disagrees with the shipped game files, **the game files win**.

## File format conventions

- Comments use `//` and `/* */`. Strings go in `"quotes"`. Keywords are case-insensitive. A file ends at `[END]` or end of file.
- A mod overrides a game file by shipping the **same relative path**.
- Prefer `USE PREVIOUS` to extend a file rather than copying it whole. Add new entries **after** `USE PREVIOUS`, never in the middle of a file.
- `info.txt` is required, and its first line must be `ICBM MOD "Name"`.
- Text the player sees goes through language files, not hardcoded strings, wherever the system supports it.

## Project rules

1. **No invented syntax.** Every keyword, event, action or function you use must be backed by a shipped game file or the reference docs. Cite it (`file:line` or doc chapter) in the plan or commit message. If something can't be verified, label it **ASSUMPTION** and raise it as a decision.
2. **You cannot run the game.** End every implementation step with a short **test checklist** for me: what to load, what to do in-game, and what I should see. Wait for my results before calling the step done.
3. **Smallest change that proves the step.** One mechanic per step. Never mix new features with refactors.
4. **Keep it compatible.** Touch as few base files as possible, so the mod coexists with other mods and survives game updates.
5. **Saves matter.** Flag any change that could break existing save games before making it.

## Phase plan (walking skeleton)

| Phase | Goal | Done when |
|---|---|---|
| **0: Recon** | Write `FEASIBILITY.md` answering the open questions below, with citations. **No mod code.** | I've reviewed the memo and approved a path |
| **1: Skeleton** | Minimal `info.txt` plus a script that shows a test `Message` every 60 s in a normal skirmish | I see the message in-game |
| **2: Units & buildings lost** | Count units and buildings lost per faction, one counter per type | The counts match what I observe in a short test war |
| **3: Warheads** | Count nuclear warheads used per faction, one counter per warhead type | Counts are correct after a small nuclear exchange |
| **4: Population** | Count population lost per faction | The count is plausible against what the game shows after a strike |
| **5: Conflict scope** | Start/stop/reset counting per conflict, with an end-of-war summary | Counts reset or summarize correctly on ceasefire/surrender |
| **6: Display** | Clean, readable presentation (messages, mission panel, or whatever Phase 0 finds) | I approve the look |
| **7: Release** | Workshop prep: `info.txt` metadata, `preview.png`, description | Ready to publish |

## Open questions (answer in Phase 0)

- [ ] Can a mod attach event scripts to **normal skirmish/sandbox games** on the standard maps, or only to campaigns/custom maps? How?
- [ ] Is there an event or function for **missiles/warheads launched or detonated**? If not, what's the closest substitute?
- [ ] Do `on each Destroyed` and `GetFactionCasualties` behave as the campaign examples suggest? What exactly do they count (units, population, both)?
- [ ] Can a script tell **which type** a destroyed unit/building/warhead was, and tell buildings apart from units?
- [ ] How can **population lost** be measured (a function, or the difference between population readings)?
- [ ] Can a script keep a **variable number of counters** (one per type), or must every type be listed by hand?
- [ ] What are the **display options**: `Message`, mission counter panels, anything else?
- [ ] How do scripts behave in **multiplayer** (desync risk)?
- [ ] Where does the game write **logs/errors** for debugging scripts?

## Open decisions (mine to make, so ask)

- [x] What counts as "a conflict": the period from a declared war to a ceasefire, tracked per faction pair where possible.
- [ ] Live display vs. end-of-war summary only, or both?
- [x] Single-player only, or multiplayer-safe? **Single-player first.**

## Decisions made (2026-12-18, after Phase 0 memo)

- **D1** Hook: replace the per-faction events files (`Maps/<map>.virtual/Events/<Faction>.txt`), keeping their original lines.
- **D2** Blitz mode stays unsupported for now. **Conquest and Standoff must work** (developer requirement, 2026-12-18).
- **Timer** Game-time intervals are fine.
- **D3** Probes P1-P6 go into Phase 1 as a separate, temporary test script.
- **D4** Cities (`VirtualCity`) are their own category, apart from units and buildings. Buildings use a hand-written type list.
- **D5** Warheads count as **launched** (expended resources), not detonated.
- **D6** Track population lost. Attributing it to a specific enemy in a multi-front war is optional, only if the game makes it practical.
- **D7** Captures (cities and regions changing hands) are **ignored**, not counted as losses. Only destroyed units, buildings and cities count. P5 still checks whether a capture moves the population figures.

## Decisions made (2026-12-18, Phase 2 plan approved as written)

- **D8** State variants are grouped by hand (`OR` of the variant names). Probe P8 tests `PRINCIPAL_TYPE(Lost)` as a temporary step; switching to it later is a separate decision.
- **D9** Buildings = the 25 Ground/Naval types with no `Speed` line in `Units/Units.txt` (list in `PHASE2_PLAN.md`, Appendix A).
- **D10** The temporary Phase 2 test display replaces the Phase 1 heartbeat on the same 1-minute timer.
- **D11** (2026-12-18) Cities never fire Destroyed, even when wiped out. Counting lost cities is deferred to Phase 4, where population is read anyway. `CT_CitiesLost` stays declared (saves) and stays at 0 for now.
- **D12** (2026-12-18) Captures: run a temporary probe (P9) first to learn whether a capture fires Destroyed for the old owner; add a filter only if it does. **Result: captures don't fire Destroyed; no filter needed** (P9, developer-confirmed).

- **D13** (2026-12-18) A MIRV counts as one warhead launch: one expended resource. Its separate warheads don't count.
- **D15** (2026-12-18, Phase 3 plan approved as written) Warhead counts go in the same temporary test popup as losses.
- **D14** (2026-12-18) One counter per missile type (option A in `PHASE3_PLAN.md` 3.2), generated from `Missile_defs.txt`, plus a total and `CT_W_Other`.
- **D16** (2026-12-18) Count launches with two triggers, `on each Launched NUKE ->(string M)` and `on each Launched EMP ->(string M)`, both feeding the same counter block. Reason: `NUKE` matches only explosions of the Nuclear type (ch15), and EMP weapons have zero-damage explosions, which the game types as EMP (`Units/explosion.txt:1723`, comments at :56, :72).
- **D17** (2026-12-18) No double counts under D16: the EMP handler skips any missile that also has a Nuclear-type explosion, because NUKE already counts it. In the base game that's only `Nuclear ASAT` (P10 3.1b: one launch fired both triggers). The list is derived from `Missile_defs.txt` + `explosion.txt` by the ch03 rule (Damage 0 = EMP; damage + PollutionSize = Nuclear). Known limit: a weapon from another mod with both explosion types would still count twice.
- **Q4** (2026-12-18) Defensive nuclear weapons (ABMs, SAMs, torpedoes, depth charges, artillery) **count**, shown per type.
- **Q5** (2026-12-18) EMP weapons count (follows from D16). Chemical and biological weapons stay out (CLAUDE.md scope: nuclear warheads).
- **Testing saves** (developer, 2026-12-18) Every test uses a new game. Older saves are not needed, so test steps carry no save-incompatibility warnings.

## Decisions made (2026-12-18, Phase 4 plan approved as written)

- **D18** The temporary popup shows population lost as raw people; rounding is Phase 6.
- **D19** A city is lost when `POPULATION_PERCENT` < 10, plus any city whose region is removed from the game (counted as original cities at start minus those still found).
- **D20** No per-enemy attribution in Phase 4; revisit in Phase 5.
- **D21** Original cities are found by a per-minute `Select CITIES` + `REGION_ORIGINAL_OWNER(REGION_ID(C))==SelfID` recount; only one int per faction (`CT_OrigCities`, start count) is saved.
- **D22** The city recount runs on the existing 1-minute timer.
- **Q7** A captured-then-destroyed city is a loss for its original owner.

## Decisions made (2026-12-18, Phase 5 plan approved as written)

- **D23** Conflict start/end: hybrid. `War_Started FOR ME` and `Ceasefire FOR ME` plus the 1-minute timer call `CT_CheckWar()`, which reads "at war" from the relations (`CT_AtWarWith(i)`), never from counting events.
- **D24** Scoping: reset every counter at conflict start and count nothing in peacetime. Population and cities use a start baseline and are frozen at conflict end. Whole-game totals are dropped.
- **D25** Enemy figures: every active faction reports its own conflict totals every minute (`CT_RU/RB/RC/RW/RN`, each `PARM SelfID PARM value`, globally). Only the player's script stores them. Population is read directly with `CT_PopulationLost(ID)`.
- **D26** Enemy figures are totals only (units, buildings, cities, warheads, population), not per type.
- **D20 (revisited)** The player's own losses are not split by enemy.
- **Q8** A war that resumes after a ceasefire is a new conflict.
- **Q9** When one enemy leaves a still-running conflict, show a short line for that pair.
- **Q10** A pair war that ends and resumes within the player's conflict: both stretches are added.
- **D23 amended** (2026-12-18, developer-approved, after P12): `on each Ceasefire FOR ME` does not load ("variable Ceasefire not defined"). A conflict's **start** is caught at once by `on each War_Started FOR ME` (P12: it fires for both sides, with the relations already changed inside the handler). Its **end** is caught by the 1-minute timer re-reading the relations, so up to a minute late. A ceasefire reads as "not at war" (A22 true, P12), so no ceasefire mask is needed. An expired ceasefire stays neutral (Q8, P12).
- **D27** (2026-12-18, developer-approved) Faction-file layout, amending D1: one section only. `FOR BOTH` holds a single call, `CT_FactionStart()`, which calls the game's `SetCommonAIEvents()` when `SelfID!=PlayerID` and then the mod's setups. `FOR AI` is removed. Reason: in an inactive faction the save keeps the unrun `EXECUTE "SetCommonAIEvents"` line, and a following non-empty `FOR BOTH` made the save unloadable ("variable BOTH not defined"). [ASSUMPTION A29] In single player, the AI factions are the active factions other than PlayerID.
- **A30 accepted** (2026-12-19, developer: "Accept recommendations"): a ceasefire followed by a new war within the same minute counts as one conflict, because the end is seen only by the 1-minute timer. No per-enemy state is added for it now.

## Commands

There's no build step. Edit text files, then load the game with the mod enabled.
- Version control: git, committed from this folder. `PROGRESS.md` is committed, per the global workflow.
- Testing: launch ICBM: Escalation → enable CasualtyTracker in the mod menu → start a skirmish (fill in which map/settings to use as the standard test game once Phase 1 works).
