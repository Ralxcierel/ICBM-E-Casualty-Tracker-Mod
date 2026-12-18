# Phase 2 plan: units, buildings and cities lost (APPROVED 2026-12-18; implemented and tested, awaiting sign-off)

Date: 2026-12-18. Status: **approved by the developer as written (2026-12-18): D8-D10 take the recommended options. Q1-Q3 answered the same day (see section 6). No Phase 2 code has been written yet.**

Source tags are the same as in `FEASIBILITY.md`:
- **[GAME]**: a shipped game file. Paths are relative to the game install.
- **[DOCS]**: icbm-mod.com, by chapter.
- **[TESTED]**: an in-game result from Phase 1 (`PROGRESS.md`).
- **[SAVE]**: seen in a save file the game wrote on this PC.

## 1. Goal

Each faction counts **its own** losses while the game runs, with one counter per type, in three categories:
- **Units**: anything that moves.
- **Buildings**: fixed sites (D4).
- **Cities** (`VirtualCity`): their own category (D4).

Captures don't count (D7). Only destroyed things do. Counts start at game start. Scoping counts to one conflict is Phase 5, so Phase 2 counts the whole game.

Phase 2 is done when the counts match what you see in a short test war.

## 2. Design

### 2.1 Hooking the event (one trigger pair per faction)

Each faction file's `FOR BOTH` section calls one setup block, `CT_LossSetup()`. It registers two triggers:

```
on each Destroyed anything ->(unit Lost) CT_CountLoss(Lost)
on each Destroyed inactive anything ->(unit Lost) CT_CountLoss(Lost)
```

Here is what backs each line:
- **Line 1** is the exact form P7 ran all game in all 10 factions, and it survived save and reload [TESTED]. `Destroyed` with no `OF` goes to the unit's **owner** (ch16) [DOCS]. So each faction counts only its own losses, with no double counting.
- **Line 2** catches units destroyed *inside* a host, such as planes in a carrier or an airport. A plain `Destroyed` doesn't fire for these (ch16, `Destroyed INACTIVE`) [DOCS].
  - `destroyed inactive <unit>` is shipped (`Scenario/Main/Main-7/EVENTS/Hostile Territories.txt:158`) [GAME].
  - **[ASSUMPTION A1]** The pairing `inactive anything` with a `->(unit X)` capture is docs-only. It may fail to parse, in which case the whole file fails to load and the error shows immediately.
    - Fallback: drop line 2 and accept that hosted units go uncounted.
    - Second fallback: `on each Destroyed inactive any {Airborne}` (the class-set form, `Scenario/Main/Main-9/EVENTS/United States.txt:117`).
- `TYPE(Lost)` gives the type name of a just-destroyed unit [TESTED P1]. Comparing strings with `==` is shipped (`Scenario/LIB/Invasion_ext.txt:68`) [GAME].

The rules learned in Phase 1 are all kept:
1. Blocks are defined above their callers.
2. Both triggers are registered from `FOR BOTH`, the last section.
3. Every count is an `int`, and no text value is saved, apart from one short debug string (see 2.6).
4. Messages are gated by `SelfID==PlayerID`.

### 2.2 Mapping a type to a counter (no dictionaries)

The language has no arrays and no dictionaries. A set can't be updated by index either (ch15 "Sets") [DOCS]. So there is **one `def int` global per type**, and `CT_CountLoss` dispatches on the type name.
- There's no `else if` (ch15 "IF / ELSE": nest a new `IF` in the `ELSE`) [DOCS]. So the dispatch is a flat run of independent tests, one per counter:
  ```
  if (T=="Fighter") CT_L_Fighter++ end
  ```
  A matched flag (`Hit`) sends everything else to the `Other` counter.
- Cost: about 73 string compares per destroyed unit. That's trivial next to the rest of the game.
- **Why not one trigger per type** (`on each Destroyed any "Fighter"`)? That would mean about 140 waiting triggers per faction, or 1,400 in every save. Every one is another line the save loader has to read back, and Phase 1 showed that loader is fragile.
- **Why not sets of counts?** A set can't be updated in place. It would have to be rebuilt on every loss. And nobody has tested how sets are written into saves, or whether they would hit the ~100-character text limit.

**How many counters, from `Units/Units.txt` [GAME]:** 77 `[UNIT]` entries.
- 1 is `VirtualCity`.
- 5 are state variants of another type (see 2.3).
- That leaves **71 types: 46 units and 25 buildings**.
- Plus **1 city** counter and **1 Other** counter, for anything not listed (missiles, if `Destroyed anything` turns out to include them; units added by other mods; `"not found"`).
- **73 ints per faction.** Appendix A lists them all.

Standoff ships no new unit types. Its `GameMode/Standoff/Units/Units.txt` only does `USE PREVIOUS` plus a commented-out `MODIFY` [GAME]. Conquest has no new unit types either. Blitz has its own unit list, but it's unsupported (D2).

**Where the counters live:** each global has to be declared in the faction file, above its `USE` lines (ch15) [DOCS]. So all 10 faction files gain 75 `def int` lines and 1 `def string`. They stay byte-identical to each other: one file is written and copied to the other 9. Saves currently show `VariableArray AllocatedSize 32` with 6 used [SAVE]; going past 32 is untested (A4).

### 2.3 State variants

Five types are a different state of another type [GAME, `Units/Units.txt`]:

| Variant | Principal type | Lines |
|---|---|---|
| `Army_Mobile_Mode` | `Army_Division` | 5681, 5722 |
| `Army_Entrenched` | `Army_Division` | 5758, 5798 |
| `Submarine_Surfaced` | `Submarine` | 2584, 2594 |
| `SSGN_Surfaced` | `SSGN` | 2767, 2779 |
| `SSBN_Surfaced` | `SSBN` | 3104, 3116 |

There are two ways to group them:
- **(a) By hand.** The `Army_Division` test becomes `T=="Army_Division" OR T=="Army_Mobile_Mode" OR T=="Army_Entrenched"`, and likewise for the other three. This uses only syntax already proven.
- **(b) With `PRINCIPAL_TYPE(Lost)`.** Ch17 describes it as "the type of the unit's principal state, the same for all its states" [DOCS]. In shipped files, `PRINCIPAL_TYPE` appears **only as a SELECT field** (`select units ... PRINCIPAL_TYPE=="Army_Division"`, `Scenario/LIB/Invasion_ext.txt:112`; `GameMode/Conquest/Maps/Events/CommonAI.txt:5`) [GAME]. Never as a function on a unit, and never on a just-destroyed unit.
  - Its advantage: state variants from other mods would group themselves.

**Probe P8 (proposed, temporary)**, in its own file `Maps/Events/CasualtyTracker_P8.txt`:

```
on each Destroyed anything ->(unit Lost) CT_P8(Lost)
```

`CT_P8` keeps two ints:
- `CT_P8Seen`: losses whose `TYPE` is `Army_Entrenched` or `Army_Mobile_Mode`.
- `CT_P8Hit`: the subset of those where `PRINCIPAL_TYPE(Lost)=="Army_Division"`.

**PASS** if `CT_P8Hit == CT_P8Seen > 0` in the save. If the function form doesn't parse, the load error says so at once. Either way, P8 gets deleted after one test.

Recommendation: run P8, but **design the counters as (a) regardless**. That works today. (b) only replaces the variant `OR`s if P8 passes and you want the robustness. **[DECISION D8]**

### 2.4 Buildings vs units

Scripts can't read a building flag. The `Class "UC_Building"` line in `Units.txt` covers only 11 types, and scripts can't see it (FEASIBILITY Q3).

So the hand-written **building list** is every type with `Type Ground` or `Type Naval` and **no `Speed` line**, meaning it can't move [GAME, `Units/Units.txt`]. That gives 25 types:
- the 11 `UC_Building` types
- 14 fixed sites:
  - `Fixed_Coastal_Gun`
  - `SRBM_Site`
  - `ICBM_Launchpad`
  - `Missile_Silo`
  - `Fixed_LW_radar`
  - `Over_Horizon_radar`
  - `Space_radar`
  - `SAM_site`
  - `ABM_Site`
  - `Laser_Defence_Complex`
  - `Security_Checkpoint`
  - `Naval_Monitoring_Station`
  - `Space_Operations_Center`
  - `Satellite_Relay_Station`

This list includes all three fixed sites seen in testing (`Fixed_LW_radar`, `Security_Checkpoint`, `Army_Base`).
- `Army_Entrenched` has `Speed 0`, but it's an army state, so it stays a unit.
- Satellites have no `Speed` line, but they're `Type Satellite`, so they count as units.
- **[ASSUMPTION A2]** "No `Speed` line" is a fair definition of "building". `Space_radar` and `Naval_Monitoring_Station` are the borderline cases.

The category is **not** stored per loss. It comes from where the counter sits in the code and the display: the `CT_L_*` counters are grouped into a unit block and a building block. A running total per category (`CT_UnitsLost`, `CT_BuildingsLost`) is kept as well, so the test display is cheap.

### 2.5 Cities

There is a separate `CT_CitiesLost` counter for `T=="VirtualCity"`. Ch15 says cities are `ANY "VirtualCity"` [DOCS].
- **[ASSUMPTION A3]** Whether a city ever fires `Destroyed` is unknown (FEASIBILITY "Smaller in-game unknowns"). A nuked city may just lose population and never be "destroyed". If the counter stays at 0 after a city is wiped out, the city category needs a different source, for example `Occupied` or a population threshold. That becomes a [DECISION] after the test. It's not solved here.

### 2.6 Captures (D7)

Captures must not count. Nobody knows yet whether a capture fires `Destroyed` for the old owner.
- Ch16 has an `Occupied` event ("Thrown when a city or unit is completely occupied") and no capture event [DOCS].
- Phase 2 **doesn't filter captures blind**. The test checks it (checklist step 5).
- If captures do fire `Destroyed`, the fix is a new [DECISION]. One candidate: skip a loss when `OWNER(Lost)!=SelfID` at the moment of the event. That is **[ASSUMPTION]**: ch17 `OWNER` is untested on a dead unit.

**Debug aid (temporary):** `CT_LastOther` is a `def string` holding the last type that hit `Other`. A type name is well under the ~100-character save limit. It lets the save show what is falling through (missiles? mod units?). It gets removed in Phase 6.

## 3. Steps (one mechanic each; you test between steps, or the two steps share one game session)

| Step | Change | Kind |
|---|---|---|
| **2.1 Cleanup** | Delete `Maps/Events/CasualtyTracker_Probes.txt`. In all 10 faction files, remove its `USE` line, the 6 probe `def int` lines and the `CT_ProbesAll()` call, along with the TEMPORARY comments. Nothing else changes. | refactor |
| **2.2 P8 probe** | Add `Maps/Events/CasualtyTracker_P8.txt` plus 2 ints, 1 `USE` and 1 call per faction file, all marked TEMPORARY. Only if D8 says run it. | probe |
| **2.3 Counters** | Add 73 counter ints (71 `CT_L_*`, `CT_CitiesLost`, `CT_L_Other`), 2 category totals and `CT_LastOther` to each faction file. Add `CT_CountLoss`, `CT_LossSetup` and `CT_ShowLosses` to `Maps/Events/CasualtyTracker.txt`. The heartbeat message becomes the test display (see "Test display" below). Update `info.txt` to version 0.2 and its description. | feature |

Each step goes through the Phase 4 self-review and the independent review loop before it reaches you.

### Test display (temporary; the real display is Phase 6)

Once a game minute, **for the player's faction only**, one `Message ... Position TopLeft`:

```
CasualtyTracker - your losses: units 12, buildings 3, cities 0, other 1
Army_Division 7, Fighter 3, Airport 2, SAM_site 1, ...
```

The second line lists only counters above 0. It's built from proven parts: string `+` int, as in the P4 message [TESTED]. This **replaces** the Phase 1 "running" heartbeat on the same timer.
- AI factions' counts are read from `SAVES/<slot>/world.txt`. That's where every faction's `CT_*` ints are saved [SAVE]. No pooling across factions yet; that's later work.
- The text is hardcoded English because it's temporary. Language files come in Phase 6.

## 4. Save compatibility (project rule 5)

A save carries each faction's `DEFINE` lines, its `USE` lines and every waiting trigger, rebuilt with its block name, for example `ON EACH DESTROYED ANYTHING -> (Lost) EXECUTE "CT_P7Lost"` (`SAVES/DATA/world.txt:75-107`) [SAVE]. On load, the game rereads the `USE`d files from disk. That means:
- **Saves made with the Phase 1 build will not load after step 2.1.** They `USE` the deleted probe file and hold triggers that call `CT_P7Lost` and `CT_P4P5`. **Flagged:** these are throwaway test saves. Use new games.
- **Phase 1 saves loaded under 2.3 wouldn't count anything** even if they did load. The new triggers are registered at game start, and an old save doesn't have them. So new games only.
- After 2.3, **renaming or removing any `CT_` block or global breaks saves made with that build**. From 2.3 on, counter names are treated as frozen, and any rename gets flagged before it's made.
- If P8 is run, its saves break when P8 is deleted. Same rule: throwaway games.

## 5. Test checklist (for you, after 2.3)

Standard test game: Atomic Earth, **Conquest**. Then the same quick check in **Standoff**.
1. Enable CasualtyTracker (0.2) in the mod menu. Start a **new** Conquest game. **Expect:** it loads with no error box.
2. Wait 1 game minute. **Expect:** the "your losses" message with all zeros.
3. Declare war and lose a few units of known types: at least one army that is **entrenched** at the time, one plane **parked in an airport or carrier** that gets destroyed with its host, one ship, and one building (airport, radar or SAM site). Write down what you lost. **Expect:** each type shows with the right count, the entrenched army counts as `Army_Division`, and the hosted plane is counted.
4. Lose or nuke a city until it's wiped out. **Expect:** note whether `cities` goes up. This tests A3; either answer is useful.
5. Let an enemy **capture** a city or region from you without destroying its units. **Expect:** no change to units, buildings or cities. If something rises, tell me what.
6. Save (SAVE1), keep playing 2 minutes, save again (SAVE2), then load SAVE1. **Expect:** it loads, and counts keep rising after the reload.
7. Tell me the slots. I'll read all 10 factions' counters and `CT_LastOther` from the saves.
8. Repeat steps 1-2 in **Standoff**.
9. ~~Plain skirmish check~~: not needed. The game has only Blitz, Standoff and Conquest, in single-player and multiplayer (developer, 2026-12-18, Q3). P6 is closed.

Step 2.1 alone is checked by step 1 plus the minute message. If P8 is run, the save from step 7 gives its result.

## 6. Open items

- **[DECISION D8]** Group state variants **(a) by hand** (recommended, proven syntax), or (b) with `PRINCIPAL_TYPE()`. Run probe P8 (step 2.2) at all? My recommendation: run P8, ship (a), and switch to (b) later only if P8 passes.
- **[DECISION D9]** Building list = "Ground or Naval type with no `Speed` line", which gives the 25 types in Appendix A. Approve, or move any type across (`Space_radar`, `Naval_Monitoring_Station`, `Army_Base`?).
- **[DECISION D10]** The temporary test display replaces the Phase 1 heartbeat (same 1-minute timer). Approve?
- **[ASSUMPTION A1]** `Destroyed inactive anything ->(unit X)` parses and fires for hosted units. The fallbacks are in 2.1.
- **[ASSUMPTION A2]** "No `Speed` line" means a building.
- **[ASSUMPTION A3]** Cities may never fire `Destroyed`. The test settles it.
- **[ASSUMPTION A4]** About 73 string compares per loss cost nothing noticeable, and 75 more ints plus 1 short string per faction don't upset the save.
- **[ASSUMPTION A5]** Units of other mods, and missiles if `Destroyed anything` includes them, land in `Other`. `CT_LastOther` shows which.
- **[QUESTION Q1] ANSWERED:** captures should be filtered out in Phase 2, ideally. If checklist step 5 shows captures firing `Destroyed`, a filter becomes step 2.4. How it filters (e.g. `OWNER(Lost)` on a dead unit, untested) will be raised as its own [DECISION] then.
- **[QUESTION Q2]** `FEASIBILITY.md`'s closing summary says "captures count as lost", but `CLAUDE.md` D7 (later) says captures are **ignored**. I'm following `CLAUDE.md`. Should I correct the line in `FEASIBILITY.md`? **ANSWERED: yes, corrected.**
- **[QUESTION Q3]** Does the new-game screen have a plain skirmish mode apart from Blitz, Conquest and Standoff? The game install has only those three `GameMode` folders. A mode with no folder would just be the base game. **ANSWERED: no. Only Blitz, Standoff and Conquest exist, in single-player and multiplayer.**

---

## Appendix A: counters (from `Units/Units.txt`, game 1.2.0)

Counter names are `CT_L_<Type>`. In the variable name, a space or `-` in a type becomes `_` (`Naval AWACS` → `CT_L_Naval_AWACS`, `Hunter-Killer_Satellite` → `CT_L_Hunter_Killer_Satellite`). The string compare uses the exact type name.

**Units (46):**
- Air: Fighter, Attack, Interceptor, Bomber, High_Speed_Bomber, AWACS, Naval AWACS, Maritime_Patrol_Aircraft, Spy_Plane, Navy_Helicopter, Spec_Ops_Helicopter, SOF_Aircraft, Attack_Helicopter, EW_Aircraft, Air_Transport, Space_Shuttle
- Naval: Carrier, Submarine (+ `_Surfaced`), SSGN (+ `_Surfaced`), SSBN (+ `_Surfaced`), Destroyer, Cruiser, Landing_Ship, Resupply_Ship
- Ground: Spec_Ops_Team, Coastal, Mobile_MRBM, Mobile_ICBM, Mobile_SRBM, Mobile_SW_Radar, AA_Site_Old, MOBILE_SAM, Terminal_ABM, Mobile_ABM_Laser, EW_MOBILE, Army_Division (+ Mobile_Mode, Entrenched), Combat_Engineers, Bomb_Truck, Heavy_Bomb_Truck, Satellite_Jammer
- Space: Satellite, Early_Warning_Satellite, Kinetic_Strike_Satellite, Laser_Defence_Satellite, Hunter-Killer_Satellite, Countervalue_Laser_Satellite

**Buildings (25):**
- `UC_Building` (11): Airport, Army_Base, Central_Command_Bunker, Cyber_Warfare_Center, Forward_Operating_Base, Improvised_Airbase, Intelligence_Center, Naval_Airport, Research_Center, Specialized_Airport, Tactical_Airbase
- Fixed sites (14): Fixed_Coastal_Gun, SRBM_Site, ICBM_Launchpad, Missile_Silo, Fixed_LW_radar, Over_Horizon_radar, Space_radar, SAM_site, ABM_Site, Laser_Defence_Complex, Security_Checkpoint, Naval_Monitoring_Station, Space_Operations_Center, Satellite_Relay_Station

**Cities (1):** VirtualCity → `CT_CitiesLost`

**Other (1):** anything else → `CT_L_Other`, with the last such name in `CT_LastOther`

Running totals: `CT_UnitsLost`, `CT_BuildingsLost`. `CT_CitiesLost` doubles as both the city counter and the city total.
