# FEASIBILITY: CasualtyTracker (Phase 0 recon)

Game version checked: **1.2.0** (install on this PC, and the version icbm-mod.com documents).
Date: 2026-12-18.

## How to read this memo

Every claim has a source tag:

- **[GAME]**: seen in a shipped game file. Paths are relative to the game install (`C:\Program Files (x86)\Steam\steamapps\common\ICBM Escalation`) unless they start with `Workshop/`, which means `steamapps/workshop/content/2647680/`.
- **[DOCS]**: from icbm-mod.com (unofficial), chapter given as `chNN`. Shipped game files win where the two disagree.
- **[LOCAL]**: seen in files the game wrote on your PC (`Fatal.txt`, `mod_config.txt`), not shipped files.
- **[ASSUMPTION]**: neither source settles it. These have to be tested in-game (see "Probes" at the end).

## Where each CLAUDE.md question is answered

| CLAUDE.md open question | Section |
|---|---|
| Scripts in normal skirmish games | Q1 (and "Game modes") |
| Missile/warhead events | Q2 |
| `on each Destroyed` / `GetFactionCasualties` | Q3 |
| Which type was destroyed; buildings vs units | Q3 ("Buildings vs units"), Q2 ("Per warhead type") |
| Measuring population lost | Q3, and "Other findings: Population" |
| A variable number of counters | Q4, "Per-type counters" |
| Display options | Q4 |
| Multiplayer | Q5 |
| Logs and errors | Q6 |

## Short answer

The mod looks **feasible** with event scripts alone, without touching the engine. Every core piece has a shipped example or a documented event:

| Need | Mechanism | Confidence |
|---|---|---|
| Run a script in a normal skirmish | Override the per-faction events files the standard maps already load | High [GAME] |
| Units and buildings lost | `on each Destroyed ... ->(unit X)`, then `TYPE(X)` | Medium: works in shipped code, but nobody calls `TYPE()` on a unit that was *just destroyed* |
| Warheads used | `on each Launched NUKE` | Medium for counting: shipped `Launched NUKE` handlers are all one-shot (no `EACH`), and MIRV behaviour is unknown. Low for per-type: untested, no shipped example. |
| Population lost | `STAT("INITIAL_POPULATION") - STAT("POPULATION")` | High for the mechanism (the game's own helper does this). Which stat best measures deaths is pending probe P5. |
| Display: `Message` | `Message ... Position TopLeft` | High: used live in every campaign |
| Display: numbers in the text | `Message "Lost: " + N` | Medium: documented, but shipped only in commented-out dev lines |
| Mission panel | Not available in skirmish without replacing the map file | Low, not recommended |
| **Blitz game mode** | **Blitz maps load no faction scripts at all** | **Not supported by this approach** (see Q1) |

Six probes for Phase 1 settle the biggest unknowns. They're listed under "Probes". A few smaller in-game unknowns are flagged where they come up.

---

## Q1. Can a mod attach scripts to normal skirmish games? How?

**Yes.** Each standard map loads one events file per faction:

- `Maps/EarthRRUltra.txt:181-210` [GAME] (Atomic Earth, the default map per `DefaultMap.txt`). Each `Player` block has `Events FromFile "Maps/EarthRRUltraV3.Virtual/Events/<Faction>.txt"`.
- Iron Curtain does the same (`Maps/IronCurtain.txt:171-200`) [GAME].
- Expanded USA's map file, `DLC/DLC_2/MAPS/ExpandedUSA.txt`, is encrypted or binary and can't be read. Its 10 files in `Maps/ExpandedUSA.virtual/Events/` are byte-identical to the Atomic Earth ones. **[ASSUMPTION]** It loads them the same way.

Every Atomic Earth and Expanded USA faction file is byte-identical; the faction name doesn't appear in them. The Iron Curtain ones are 104 bytes instead of 107 and differ only in their `USE` path (`Maps/IronCurtain.Virtual/...`). `Maps/EarthRRUltraV3.virtual/Events/Europe.txt` [GAME] is the whole file:

```
USE "Maps/EarthRRUltraV3.Virtual/Events/CommonAI.txt"

FOR AI
  SetCommonAIEvents()

FOR BOTH

END
```

`FOR AI` / `FOR PLAYER` / `FOR BOTH` switch which kind of faction runs the lines below them (ch15) [DOCS]. `FOR PLAYER` is used in `Scenario/Main/Main-1/EVENTS/United Nations.txt:25` [GAME]. The `FOR BOTH` section is empty, so it's a natural place for our code.

A mod replaces a game file by shipping the same relative path (ch00 §3) [DOCS]. A Workshop mod already does this for map event files: SHADOW GOVERNMENT ships `Workshop/3739365508/Maps/EarthRRUltraV3.virtual/Events/CommonAI.txt` [GAME].

### Three ways to hook in

| Option | What we'd ship | Runs for the human player? | Conflicts with |
|---|---|---|---|
| **A. Faction files** (recommended) | All 10 `Events/<Faction>.txt` files per map. Each keeps the original lines and adds our code under `FOR BOTH`. Shared logic goes in one new file of `BLOCK`s that each faction file `USE`s. | Yes | Any mod that also replaces these faction files. None of your installed mods do. |
| B. `CommonAI.txt` | One file per map, or the shared `Maps/Events/CommonAI.txt` that each map's copy `USE`s (the Conquest mode already overrides it: `GameMode/Conquest/Maps/Events/CommonAI.txt`) | **No**: `SetCommonAIEvents()` is only called under `FOR AI` (`Europe.txt:3-4`) | SHADOW GOVERNMENT replaces the per-map copies (`Maps/EarthRRUltraV3.virtual/Events/CommonAI.txt`, `Maps/IronCurtain.virtual/...`) and redefines `SetCommonAIEvents`. It is installed but not in your `mod_config.txt`. |
| C. Map file | `Maps/EarthRRUltra.txt` | Yes | City Landmarks Expansion (enabled on your PC with `AllowOutdated`) replaces this file with a copy made for 1.0.0. The map file is also large and changes with game updates. |

`USE PREVIOUS` is documented for data files only (ch00 §3) [DOCS]. Nothing says it works on event scripts, so with option A we replace each faction file whole. Since the originals are about 107 bytes, this is cheap. If a game update changes them, we'd need to re-sync by hand.

Constraints that shape the code (ch15) [DOCS]:
- A `USE`d file may contain only `BLOCK`s and `USE` lines. A global `def` there is silently dropped, along with everything after it. So **global counters must be declared at the top of each faction file**, before its `USE` line. The shipped campaign files do this: `Scenario/Main/Main-10/EVENTS/China.txt` declares its globals in lines 1-18 and `USE`s at line 19 [GAME].
- Every file in a `USE` chain shares one namespace, so our blocks get a prefix (for example `CT_`) to avoid clashing with other mods.
- A faction that is not in play may not run its script at all. The map keyword `ExecuteEventsForNonActive` controls this (ch15) [DOCS]. It isn't used in any shipped file.

### Game modes

- **Blitz:** the Blitz versions of the maps (`GameMode/Blitz/MAPS/EarthRRUltra.txt`, `IronCurtain.txt`, `DetailedEarth8.txt`) define their `Player` blocks with **no `Events FromFile` lines at all** [GAME]. Option A's files would never load there, and the tracker would be silent. Supporting Blitz would mean replacing those map files (option C), with the conflict risk that brings.
- **Conquest:** replaces the shared `Maps/Events/CommonAI.txt` [GAME]. It probably still loads the normal maps' faction files. **[ASSUMPTION]**, covered by probe P6.
- **Standoff:** has no map files of its own (`GameMode/Standoff` holds only AI and Units folders) [GAME], so it probably uses the standard maps. **[ASSUMPTION]**

### Timers (needed for Phase 1)

A repeating timer is `on each tick +<time> <action>`, with `SECONDS()`, `MINUTES()` or `HOURS()`. Shipped: `ON EACH Tick + MINUTES(5 + RAND(3)) CheckArmiesAndBases()` (`Scenario/Main/Main-1/EVENTS/China.txt:108`) and `on tick +MINUTES(1) ...` (same file, line 72) [GAME].
- **[QUESTION]** These are **game-time** minutes. The Phase 1 target of "every 60 s" will speed up or slow down with game speed. Is that acceptable, or do you mean real-time seconds? There may be no real-time timer.

## Q2. Is there an event for missiles or warheads?

**Yes, two:**

- `Launched <missile> [AT unit] [TARGET faction/region]`. It's sent to the **launcher's owner** (ch16) [DOCS]. Shipped uses: `on launched NUKE ...` in `Scenario/Main/Main-6/EVENTS/United States.txt:197`, and `ON LAUNCHED NUKE ...` in `Scenario/Main/Main-5/Events/NATO Western Command.txt:138` [GAME].
- `Exploded <missile> [IN faction/region] [BY faction]`. It's sent to **every faction that can see the explosion** (ch16) [DOCS]. Shipped use: `ON EACH Exploded NUKE CheckPopulation()` in `Scenario/Main/Main-2/EVENTS/Cuba.txt:233` [GAME].

Because `Launched` reaches only the launcher's owner, each faction's script counts **its own** warheads with no double counting. That makes `Launched` the better event for "warheads used". `Exploded` would be counted once by every faction that sees it.

Filters include `NUKE`, `CHEM`, `BIO`, `EMP`, `GENEVA "x"` and `AI_CATEGORY "x"` (ch16) [DOCS]. The names `geneva "High-Yield Nukes"` and `ai_category "Tactical Nuclear"` appear in `GameMode/Conquest/Maps/Events/CommonAI.txt`, but only with `ENABLE`/`DISABLE Missiles` and `on attacked anything by ...` [GAME]. `Launched geneva "..."` is shipped: `on Launched geneva "Chemical" throw "Authorise chem" globally` (`Scenario/Main/Main-10/EVENTS/United States.txt:126`) [GAME]. Only `ai_category` combined with `Launched` rests on [DOCS] alone. Every shipped `Launched NUKE` handler is one-shot; `ON EACH Launched` appears only with `Hosted`, so `on each Launched NUKE` itself is [DOCS] syntax.
- **Fallback if P2 fails:** count per category instead of per missile, with one `on each Launched` handler per filter (`NUKE`, `geneva "High-Yield Nukes"`, `ai_category "Tactical Nuclear"`, ...), or one handler per hand-listed missile name.

**Per warhead type:**
- The docs say a missile parameter can be captured as its ID string, and that converting it to a unit gives the **launcher**, not the missile (ch15, "Event embedded variables") [DOCS]. No shipped file captures a missile on `Launched`. The only shipped captures with `Launched` are on `Launched Hosted`, a different event for units launched from a host, such as aircraft (`Scenario/Main/Main-10/EVENTS/Common Major.txt:286`) [GAME]. **[ASSUMPTION]** that `on each Launched NUKE ->(string M)` gives a usable missile type name. This needs a probe.
- There are 221 `[MISSILE]` definitions in `Units/Missile_defs.txt` [GAME]. So per-type counters must be built at runtime, not written out by hand.
- **[QUESTION]** Does a MIRV fire one `Launched` event or one per warhead? Not documented. If it's one, then "missiles launched" and "warheads used" are different numbers.

## Q3. What do `on each Destroyed` and `GetFactionCasualties` actually count?

**`GetFactionCasualties` counts population, not units.** It's a script helper the game ships, not an engine function. `Scenario/LIB/Common.txt:1-3` [GAME]:

```
BLOCK int GetFactionCasualties(int ID)
  return STAT("INITIAL_POPULATION", ID) - STAT("POPULATION", ID)
END
```

`GetFactionTrueCasualties` (`Common.txt:5-7`) does the same with `INITIAL_ORIGINAL_POPULATION - ORIGINAL_POPULATION`. That's population loss — the mod's Phase 4.

**`Destroyed`** with `ON EACH` fires once for each destroyed unit. Without `EACH`, a trigger fires once and is removed (ch16) [DOCS], so every counter must use `ON EACH`.
- `Destroyed <unit>` with no `OF` is sent to the **owner** of the lost unit (ch16) [DOCS]. So each faction's script naturally counts its own losses.
- `Destroyed <unit> OF <faction>` is sent to the **destroyer**. Shipped: `ON EACH Destroyed ANYTHING OF "Communist Forces"` in `Scenario/Main/Main-3/EVENTS/United States.txt:97` [GAME].
- Capturing the lost unit works: `on each destroyed SouthChinaSeaAssets ->(unit ThisDestroyed) DestroyedOneFromChinaSea(ThisDestroyed)` in `Scenario/Main/Main-9/EVENTS/China.txt:340` [GAME].
- Aircraft or other units destroyed **inside** a carrier or base raise `Destroyed INACTIVE`, not `Destroyed` (ch16) [DOCS]. Shipped: `on destroyed UnitID OR destroyed inactive UnitID` in `Scenario/Main/Main-7/EVENTS/Hostile Territories.txt:158` [GAME]. We need both, or hosted planes will be missed.
- `TYPE(unit)` returns the type name string. Shipped: `if (TYPE(This)=="Landing_Ship")` in `Scenario/LIB/Invasion_ext.txt:68` [GAME].
- **[ASSUMPTION]** `TYPE()` still returns the type name for a unit captured in a `Destroyed` event. The docs say `TYPE` gives `"not found"` for a missing unit and are silent about a just-destroyed one. No shipped file calls `TYPE()` on a destroyed unit. **This is the biggest risk in the project.** If it fails, there are three fallbacks, from most to least detailed:
  1. One handler per unit type: `ON EACH (Destroyed Any "Submarine" OR Destroyed Any "Spec_Ops_Team") ...` (`Scenario/Main/Main-2/EVENTS/Cuba.txt:190`), which is the owner-side form we need [GAME]. The `OF` form, as in `ON EACH (Destroyed ANY "Airport" OF "Cuba")` (`Scenario/Main/Main-2/EVENTS/United States.txt:55`), counts the *enemy's* losses instead. Either way, this works but means listing every type by hand.
  2. Count every few seconds with `SELECT` by type and compare with the last count. Shipped: `select units ... AND CLASS==Ground AND ... PRINCIPAL_TYPE in {...} INTO Targets` (`Scenario/LIB/Invasion_ext.txt:218`) [GAME]. This avoids calling `TYPE()` on a dead unit. But it also counts units that were captured or merged, and it costs more CPU.
  3. Buckets by class instead of type. The class-set syntax is shipped as `on each Destroyed any {Naval, Subwater} of "China"` (`Scenario/Main/Main-9/EVENTS/United States.txt:117`) [GAME]. That example is the destroyer-side `OF` form; counting our own losses would drop `of "<faction>"`.
- The attacker can be filtered too: `ON Destroyed any "ICBM_Launchpad" ATTACKER "United States"` (`Scenario/Main/Main-2/EVENTS/Soviet Union.txt:103`) [GAME]. This would allow "lost to whom" breakdowns later, if wanted.
- **[QUESTION]** Units and cities can be **captured** rather than destroyed (`MinTimeToOccupyCity` / `MinTimeToOccupyUnit`, `Units/Units.txt:5-6`) [GAME]. Does a capture fire `Destroyed` for the old owner? Unknown. There is also a `Region_Occupied` event (many shipped uses). Whether a captured unit counts as lost is decision D7.
- Shipped code does use a just-destroyed unit held via `->(unit ...)`: `SouthChinaSeaAssets-=ThisDestroyed` (`Scenario/Main/Main-9/EVENTS/China.txt:12`) [GAME]. That suggests the reference stays valid after death, but it doesn't prove `TYPE()` works on it. That file also gathers `OWNER==SelfID` units before handling `on each destroyed` (lines 338-340), which fits "Destroyed goes to the owner".

**Buildings vs units:**
- Scripts have no "is a building" check. `CLASS()` returns things like Ground, Naval, Airborne and City (ch17) [DOCS], with no separate class for structures.
- The unit data does carry `Class "UC_Building"` for 11 types in `Units/Units.txt`: Airport, Army_Base, Central_Command_Bunker, Cyber_Warfare_Center, Forward_Operating_Base, Improvised_Airbase, Intelligence_Center, Naval_Airport, Research_Center, Specialized_Airport, Tactical_Airbase [GAME]. Not every unit has a `Class` line, though. For example, the missile silo has none. That field isn't a complete list, and scripts can't read it anyway.
- So the mod needs a **hand-written list of building type names**. Anything not on it counts as a unit. Types added by other mods would also count as units until added to the list.
- Cities (`VirtualCity`) are units too. Whether a destroyed city should count as a "building" is your call (see decisions).

## Q4. What display options are there?

- **`Message`**. It shows a box on screen. Syntax: `Message <text> [Position TopLeft|Center|...] [Portrait "<image>"] [NoOK] [DIM]` (ch16) [DOCS]. The shipped campaigns always use `Message UI_STRING(<id>) Position TopLeft Portrait ...` [GAME, many files].
- **Text built at runtime:** `+` joins strings, and numbers convert to text: `Message "Targets: " + Targets` (ch15/16) [DOCS]. The game's own developers did this in debug lines that are now commented out: `//  message "SizeOf FoundShips = " + SIZE_OF(FoundShips)` in `Scenario/LIB/Invasion_ext.txt:79` [GAME]. String + unit joining is live code: `throw "Rescued " + DeployedUnit` in `Scenario/Main/Main-6/EVENTS/United States.txt:75` [GAME].
- **A `Message` reaches every player's screen** (ch16) [DOCS]. With 10 faction scripts, letting each one post would spam the player. Only one script should post, or the scripts should pool their numbers first (next section).
- **Mission panel counters** (`Mission "X" add 1`, used in `Scenario/Main/Main-9/EVENTS/United States.txt:117`) need the mission declared in the map file's `ScenarioInfo` block (`Scenario/Main/Main-9.txt:44-96`) [GAME]. The docs say `Mission` does nothing outside a scenario (ch16) [DOCS]. Using it would mean replacing the map file (option C) and declaring every counter up front, which rules out runtime per-type counters. **Not recommended.**
- No other on-screen output was found. Ch11 (missions and `ScenarioInfo`) and ch12 (language files) were not read yet. They could matter for Phase 6 (Display).

### Pooling counts across factions

Each faction's script only hears about **its own** losses and launches. The player's script never hears about two AI factions fighting each other. So to show everyone's numbers in one place, every faction has to report to a single collector:
- `throw "<name>" globally` sends a custom event to all factions. Examples: `throw "Global War" globally` [GAME, many files]. A custom event can carry up to two values with `PARM`: `throw "auto invasion region" PARM TargetRegion` in `Scenario/LIB/Invasion_ext.txt:344` [GAME], and ch15/16 [DOCS].
- **Sending** a string in `PARM` is shipped code: `TargetRegion` there is a `def string` (`Invasion_ext.txt:299`) [GAME]. **[ASSUMPTION]** The receiving side can read it back, through a `->(string X)` capture on the custom event (ch15) [DOCS]. No shipped handler for that event exists. Needs a probe.

### Per-type counters

The script language has no dictionaries or maps (ch15) [DOCS]. It has **sets**: ordered lists that allow duplicates, of any one element type, with `+=` to append, `SIZE_OF`, `GET_ELEMENT` and `IN` (ch15) [DOCS]. `+=` and `GET_ELEMENT` are used in `Scenario/LIB/Invasion.txt:116-126` [GAME]. Two workable designs:
1. Append each lost type name to a set, duplicates included, and count when displaying. Simple. Gets slower as the war goes on, but should be fine at war scale. **[ASSUMPTION]**
2. Keep two parallel sets, one for type names and one for counts. Faster to display, but it needs a way to update one element in place. No shipped file shows that (`SET_ELEMENT` isn't used anywhere). Removing from a set with `-=` is shipped (`Invasion_ext.txt:258`) [GAME], but it doesn't give an in-place update. Ch17 wasn't checked for this in detail.

## Q5. How do scripts behave in multiplayer?

- Scripts run on the **host** only (ch15) [DOCS]. A `Message` is shown to every player (ch16) [DOCS].
- `CURSOR` and `SELECTED` are local to each computer and must not drive game logic (ch17) [DOCS]. We wouldn't need them.
- The docs say nothing else about desync. A host-only, read-only counter that doesn't change game state should carry little risk. **[ASSUMPTION]**: untested, and it can't be tested without two machines. The cheats build reports "Sync check failed!" when copies diverge (ch10) [DOCS].
- One multiplayer problem: since `Message` goes to everyone, all players would see the same tracker. Per-player views look impossible with `Message`.

## Q6. Where do logs and errors go?

- **`Fatal.txt`** in `Documents/My Games/ICBM-Escalation/` [LOCAL: present on your PC, last written 2026-12-17]. It logs mod loading (`+MOD ...`), mods skipped for being outdated, and warnings with a file and line. Ch00 §9 says fatal data-loading errors go here [DOCS]. Whether script *syntax* errors are logged here is unconfirmed.
- Script **loading** errors (bad syntax, unknown unit, faction or missile names) stop the map loading (ch15) [DOCS]. The Mod tool (`ICBM_MOD.exe`, shipped) lists them under Scenario → Events (ch15, ch21) [DOCS].
- **Runtime:** no log. Debugging is done with `Message "x = " + x` (ch16) [DOCS].
- The cheats build `ICBM_CHEATS.exe` ships with the game (ch10) [DOCS].

## Other findings that affect the plan

**Conflict start and end (Phase 5).** All of these exist:
- `on WAR_STARTED BETWEEN "A" AND "B"` (`Scenario/Main/Main-10/EVENTS/China.txt:26`) [GAME], and `War_Started FOR X` for any war of X (ch16) [DOCS].
- `ON SURRENDERED <faction>` (many shipped files) [GAME].
- `ON Game_Finished` (`Scenario/Main/Main-11/EVENTS/United States.txt:140`) [GAME].
- `Ceasefire` is in the documented event list (ch16) [DOCS]. No shipped script uses it as an event; `CeaseFire` appears only as a map keyword (e.g. `Scenario/Main/Main-1.txt:111`) [GAME].

**Population (Phase 4).**
- `STAT` names `POPULATION`, `INITIAL_POPULATION`, `ORIGINAL_POPULATION` and `INITIAL_ORIGINAL_POPULATION` [GAME: `Common.txt`; DOCS ch17].
- **[ASSUMPTION]** `POPULATION` includes regions a faction conquers. In that case, conquering cities would hide real deaths. The `ORIGINAL_POPULATION` pair (used by `GetFactionTrueCasualties`) probably counts only a faction's starting territory, which makes it the better measure of people killed. Needs a probe.
- There's also an event, `on Population less 20 Surrender` (`Scenario/Main/Main-11/EVENTS/China.txt:7`) [GAME]. Ch16 says the number is a percentage [DOCS].

**Save games.**
- The docs say trigger state is written into saves (ch15) [DOCS]. They don't say whether `def` variable values (our counters) are. **[ASSUMPTION]** that they survive save/load. Needs a probe.
- Turning the mod on or off partway through a saved game is a separate risk. We should test it before release.

**Compatibility.**
- None of your installed mods replace the skirmish faction files.
- City Landmarks Expansion (enabled on your PC with `AllowOutdated`) replaces `Maps/EarthRRUltra.txt` and `Maps/IronCurtain.txt` but keeps the same `Events FromFile` paths in both (`Workshop/3856995706/.../EarthRRUltra.txt:183+`, `.../IronCurtain.txt:173+`) [GAME], so option A sits fine on top of it.
- SHADOW GOVERNMENT redefines `SetCommonAIEvents` in `CommonAI.txt`. Option A keeps calling `SetCommonAIEvents()` for AI factions exactly like the original, so that mod keeps working.

---

## Probes (in-game tests that settle the assumptions)

None of these can be tested without running the game. A single temporary test script in Phase 1 could check all of them on top of the 60-second test message:

| # | Question | What the test shows |
|---|---|---|
| P1 | Does `TYPE(X)` work on a unit captured in `on each Destroyed`? | A message with the type name, or `"not found"`, when you lose a unit |
| P2 | Does `on each Launched NUKE ->(string M)` give a usable missile type? | A message with a missile name when you fire a nuke |
| P3 | Can a string sent with `throw ... globally PARM` be read back by another faction's script? | A message from the receiving faction's script |
| P4 | Do `def` counters survive save and load? | The count before saving equals the count after loading |
| P5 | Does `POPULATION` or `ORIGINAL_POPULATION` change when a city is conquered without being nuked? | Both values printed before and after a conquest |
| P6 | Do the faction scripts load in each game mode (standard, Conquest, Standoff)? Blitz is expected to fail. | The 60-second message appears, or doesn't |

Smaller in-game unknowns get checked later:
- **MIRVs**, during Phase 3: one `Launched` event per missile, or one per warhead?
- **Captures**, during Phase 2: does a captured unit fire `Destroyed`?
- **Expanded USA** loads its faction files like Atomic Earth (its map file can't be read).
- **Non-active factions:** do their scripts run at all? This affects counts for factions nobody plays.
- **Destroyed cities:** does a nuked or captured city (`VirtualCity`) fire `Destroyed`? D4 depends on this.
- **Speed of per-type design 1** in a long war.
- **Script syntax errors in `Fatal.txt`:** whether they're logged there shows up the first time one happens.
- **Turning the mod on or off mid-save**, and **multiplayer desync**: before release.

---

## Decisions for you

- **[DECISION] D1: How to hook in.** My recommendation is option A (replace the per-faction events files). It's the only option that covers the human player without replacing the map file.
- **[DECISION] D2: Maps and modes.** Start with Atomic Earth only, which is the default map, and add Iron Curtain and Expanded USA later? Each map means another 10 faction files. Leave Blitz unsupported? Supporting it means replacing the Blitz map files. Note: `Fatal.txt` reports the America DLC (which has Expanded USA) as "not activated" on this PC, so you may not be able to test that map.
- **[QUESTION] Timer:** is a game-time "every 60 s" fine for Phase 1 (see "Timers")?
- **[DECISION] D3: Probes.** Add P1-P6 to Phase 1 as a separate, temporary test script? CLAUDE.md currently scopes Phase 1 to the 60-second message only. Testing P1 early matters, because if it fails, Phase 2's design changes.
- **[DECISION] D4: Buildings.** Use a hand-written list of building types, starting from the 11 `UC_Building` types plus silos and other fixed sites we confirm. Should cities (`VirtualCity`) count as buildings, get their own counter, or be left out because population covers them?
- **[DECISION] D5: Warheads.** Count "used" as launched (the launcher's side, counted once), detonated, or both? Launched is my recommendation. Intercepted missiles would show as launched but never detonated.
- **[DECISION] D7: Captures.** Should a unit or city that is captured, not destroyed, count as lost?
- **[DECISION] D6: Population measure.** `ORIGINAL_POPULATION` (people lost from a faction's starting territory) or `POPULATION` (all people it controls)? Pending P5.
- Still open from CLAUDE.md:
  - what counts as "a conflict"
  - live display, end-of-war summary, or both
  - single-player only or multiplayer-safe

  Two findings bear on these. A `Message` shows on every player's screen. And getting numbers from all sides onto one screen requires the factions to pool their counts.

## Not yet researched

- Ch11 (missions and `ScenarioInfo`) and ch12. Ch12's language files are needed for Phase 6 (Display), its `info.txt` keywords for Phase 7 (Release). Neither is needed before Phase 1.
- Whether ch17 documents a way to update one element of a set in place (only matters for per-type counter design 2).
- How `DLC/DLC_2/MAPS/ExpandedUSA.txt` loads its events. The file is unreadable (encrypted or binary).

---

## Developer decisions (2026-12-18)

Recorded in CLAUDE.md under "Decisions made". In short: option A; Blitz unsupported; game-time timer OK; probes approved; cities are a separate category; warheads counted at launch; population tracked, per-enemy attribution optional; captures are ignored, not counted as lost (corrected 2026-12-18 to match CLAUDE.md D7); single-player first; a conflict runs from war declaration to ceasefire, per faction pair where possible. Still open: live display vs end-of-war summary (needed by Phase 6).

