# Phase 5 plan: conflict scope (start, stop, reset, end-of-war summary)

Date: 2026-12-18. Status: **APPROVED by the developer as written (2026-12-18): D20, D23-D26 and Q8-Q10 take the recommended options (recorded in CLAUDE.md).** It went through 3 independent review rounds, the workflow's cap. Round 3's fixes were applied and not re-reviewed (section 7).

**Amended after P12 (2026-12-18, D23 amendment approved by the developer):** `on each Ceasefire FOR ME` doesn't load, so there is no Ceasefire trigger. A conflict's start is caught at once by `on each War_Started FOR ME`, and its end by the 1-minute timer, up to a minute late. P12 showed A22 is true (a ceasefire reads as "not at war"), so the ceasefire-mask fallback is dropped. Sections 2, 3.1-3.3, 4, 5 and 6 are updated to match.

Source tags, as in the earlier plans: [GAME] shipped game file, [DOCS] icbm-mod.com, [TESTED] seen in-game by our probes, [SAVE] read from a save file.

## 1. Goal

From CLAUDE.md:
- Start, stop and reset counting per conflict, with an end-of-war summary.
- A conflict runs from a declared war to a ceasefire, tracked per pair of factions where possible (decision, 2026-12-18).
- Done when counts reset or are summarized correctly on a ceasefire or surrender.

The project goal also applies (developer, 2026-12-18): the player should see **their own losses and their opponents' losses** side by side. So enemy figures must reach the player's script. Phase 5 builds that data path; the finished look is Phase 6.

Today every count covers the whole game, peacetime included. Each faction counts only its own losses, and the popup shows only the player's.

## 2. What we know

**Diplomacy events.** All of them are "common": every active faction's script receives them [DOCS ch16, "Relations between factions"].
- `War_Started [(BETWEEN | FOR) race_parm [AND race_parm]]`. `FOR X` matches any war of X.
  - It also fires when a mutual-defence alliance pulls a faction into a war [DOCS ch16].
  - Shipped: `ON WAR_STARTED BETWEEN "China" AND "Russia"` (`Scenario/Main/Main-10/EVENTS/China.txt:26`) and `on WAR_STARTED BETWEEN ME AND "Suspected Havens"` (`Scenario/Main/Main-7/EVENTS/US Coalition.txt:74`, so `ME` is accepted here) [GAME].
  - The `FOR ME` form is docs-only. **P12: it loads, and fires once per war for both sides, with the relations already changed inside the handler** [TESTED].
- `Ceasefire [(BETWEEN | FOR) race_parm [AND race_parm]]`. The docs say it is thrown when a war between two factions ends, and that a peace treaty between factions not at war doesn't throw it.
  - No shipped script uses it as an event. Docs-only.
  - **P12: `on each Ceasefire FOR ME` does not load** ("variable Ceasefire not defined") [TESTED]. Not used.
- `Surrendered race_parm` is "thrown when a faction surrenders". Shipped: `ON SURRENDERED ME` (`Main-10/EVENTS/Chinese Aligned Nations.txt:20`) [GAME].
- `Game_Finished` fires on 100% pollution, when the end-game countdown runs out, when one permanent alliance is left, or (single player) when the player's faction surrenders [DOCS]. Shipped: `ON Game_Finished` (`Main-11/EVENTS/United States.txt:140`) [GAME].
- None of these events documents a `->( )` capture, so a handler can't learn which enemy was involved. It has to check the relations itself.
- **Not documented:**
  - a peace event
  - an annexation event
  - an event when a ceasefire runs out
  - what a ceasefire does to the relation functions below

**Diplomacy functions** [DOCS ch17, "Factions and relations"]
- `ENEMIES(f, g)` gives 1 if f and g are at war. Shipped: `if (ENEMIES(SelfID, index))` (`Scenario/LIB/Invasion_ext.txt:247`) [GAME]. That shipped loop never increments `index`, so only the function call is cited, not the loop.
- `ENEMIES(f)`, with one argument, gives a bitscale of f's enemies; `GET_BIT(b, n)` tests bit n. The same pattern is shipped for allies: `def int MyAllies = Allies(SelfID)` (`Scenario/LIB/Invasion.txt:383`), `GET_BIT(MyAllies, OWNER)` (`:386`) and `ALLIES(SelfID)` (`Invasion_ext.txt:96`) [GAME]. One-argument `ENEMIES` is docs-only.
- `GET_ENEMIES(f)` gives the set of faction IDs at war with f. Shipped: `def set EnemyIDs = GET_ENEMIES(MyID)` (`Scenario/LIB/Invasion.txt:347`) [GAME].
- `GET_RELATIONS(f, g)` gives 0 at war, 1 neutral, 2 allies, 3 permanent allies. Docs-only.
  - The saves use the same coding. Each faction block has a `Relations` row with one value per faction ID. In the 4.3 test's `DATA` save, North America's row is `1 0 1 1 1 1 1 1 1 1` (world.txt:679) and Central America's is `0 1 1 ...` (:1498): the two were at war [SAVE].
  - **A separate `CeaseFire` row** sits under it (all 0 there). So the game may keep a ceasefire apart from the war relation. See A22.
- `SURRENDERED(f)`, `FACTION_ACTIVE(f [, include_surrendered])` and `GET_FACTIONS([include_surrendered])` are docs-only.
- `CURRENT_TICK` is the current game tick. Shipped: `if (CURRENT_TICK>=EnemyAttackTimer)` (`Main-11/EVENTS/United States.txt:104`) [GAME]. `MINUTES(1)` = 3600 ticks [DOCS].

**War settings in the two supported modes**
- **Peace timer:** Conquest and Standoff both have `PeaceTimer 36000` (`GameMode/Conquest/NewGameSettings.txt:21`, `GameMode/Standoff/NewGameSettings.txt:21`) [GAME]. That's 10 minutes with no war at the start.
- **Ceasefire length:**
  - The DATA save holds `CeasefireTimeout 36000` and `PeaceTreatyTimeout 90000` (world.txt:8182-8183) [SAVE].
  - Ch20 says the player picks a ceasefire's length on a slider, from that minimum (10 minutes) up to 6 times it [DOCS].
  - **What happens when it runs out isn't documented:** war again, or neutral.
- **Surrender:** Conquest sets `AutoSurrenderThreshold 0.1` (`GameMode/Conquest/NewGameSettings.txt:32`). In Standoff the line is commented out (:32), so the default applies.
  - All 31 local saves hold `AutoSurrenderThreshold 0.100000` [SAVE]. Expect surrenders in long wars in both modes.

**Sending values between factions**
- `throw "name" PARM a PARM b globally` carries at most two values. The receiver catches them with `->(int X)`.
  - The shipped `throw "auto invasion region" PARM TargetRegion` (`Scenario/LIB/Invasion_ext.txt:344`) [GAME] backs only the PARM syntax: it sends a string, without `globally`.
  - The int capture combined with `globally` rests on probe P3 [TESTED]: 7 of 7 and 9 of 9 AI senders reached the player's script with their values.
- `GLOBALLY` also reaches the thrower's own script [DOCS ch16]. `throw ... TO <faction>` is docs-only. The plan uses `globally` with checks in the receiver: the tested form.
- Nothing in ch15-17 lets a script read another faction's globals. So unit, building, city and warhead counts must be sent.
- **Population** of any faction can be read directly. `CT_PopulationLost(ID)` already takes a faction ID (Phase 4).

**Who learns about a kill** [DOCS ch16, FEASIBILITY.md Q3]
- `Destroyed <unit>` without `OF` goes to the unit's owner. Each faction counts its own losses that way today.
- `Destroyed <unit> OF <faction>` goes to the **destroyer**. Shipped: `ON EACH Destroyed ANYTHING OF "Communist Forces"` (`Main-3/EVENTS/United States.txt:97`) [GAME].
  - That makes a true per-pair figure possible: kills inflicted.
  - It misses kills by allies, the enemy's warheads, and the population it lost to us.
- A unit loss carries no attacker, so a faction's own losses can't be split by enemy. Only population can be, through `Casualties ... ATTACKER` (P11, with the current-owner caveat; D20).

## 3. Design

### 3.1 What a conflict is, per faction

- A faction is **in a conflict** while it is at war with at least one faction.
- The conflict **starts** when its first war starts.
- It **ends** when it is at war with no one. The last war may have ended by a ceasefire, a surrender, or anything else.
- Overlapping wars are one conflict. If North America fights Central America and Europe joins before that war ends, that's one conflict for North America.
- **"At war with i"** is worked out by one block, `CT_AtWarWith(i)`, never by counting events. Then a missed or doubled event can't leave the state wrong, and an end the docs don't cover (ceasefire expiry, surrender, annexation) is still caught.
  - Planned rule: i != SelfID, `ENEMIES(SelfID, i)` true (shipped form `if (ENEMIES(SelfID, i))`), i has not surrendered, and `FACTION_ACTIVE(i)==1` (docs-only; the 4.3 test had 8 inactive factions).
  - A faction that has **itself** surrendered is at war with no one for this purpose: `SURRENDERED(SelfID)==1` ends its conflict. Otherwise a surrendered AI whose relations stay "at war" would keep counting and reporting.
  - The two open points, after P12:
    - **[ASSUMPTION A22] TRUE (P12):** during a ceasefire, `ENEMIES`, `GET_RELATIONS` and `GET_ENEMIES` all report "not at war"; the save's `Relations` row is 1 (neutral), and the `CeaseFire` row holds the ceasefire's expiry tick. **No ceasefire mask is needed.**
    - **[ASSUMPTION A23] still open:** a surrendered faction no longer counts as an enemy. The rule keeps `SURRENDERED(i)==0` (docs-only, loaded in P12), so beating your only enemy ends your conflict even if the relation stays at war. Ch17 says one-argument `FACTION_ACTIVE` is already 0 for a surrendered faction, which would make the check redundant, but P12 saw no surrender, so step 5.2 keeps it.

**[DECISION D23] How the start and end are detected.**

| Option | How | Notes |
|---|---|---|
| **A (recommended)** | **Hybrid** (superseded in part: no Ceasefire trigger, see the amendment below). `on each War_Started FOR ME` and `on each Ceasefire FOR ME` call `CT_CheckWar()`, and so does the existing 1-minute timer. `CT_CheckWar()` compares "at war now" with the stored state. | Starts and ends are caught at once if the relations have already changed when the event fires (P12 records this inside the handlers). The timer catches the rest, at most a minute late. Both event forms are docs-only. |
| B | Timer only | Shipped forms only. A conflict starts up to a minute late, and its first minute's losses aren't counted. |
| C | Events only | Exact timing, but anything the events miss leaves the state wrong. |

**D23 amended (2026-12-18, developer-approved, after P12):** option A without the Ceasefire trigger, which doesn't load. `on each War_Started FOR ME` calls `CT_CheckWar()`, so a conflict **starts** at once (P12: the relations have already changed inside the handler). The 1-minute timer calls it too, so a conflict **ends** up to a minute after the last war ends (by ceasefire, surrender or anything else).

**[QUESTION Q8] A ceasefire runs out and the same war resumes. Same conflict, or a new one?**
- Decided: **a new conflict.** That matches "from a declared war to a ceasefire": the ceasefire ended the old one, and its summary was already shown.
- P12: an expired ceasefire leaves the pair **neutral**, with no new `War_Started`. A war resumes only by a new declaration, which fires `War_Started` and starts a new conflict.

### 3.2 Scoping the counters

**[DECISION D24] How the counts are scoped to a conflict.**

| Option | How | Notes |
|---|---|---|
| **A (recommended)** | **Reset and gate.** When a conflict starts, set every counter to 0. While no conflict runs, the loss and launch handlers count nothing. | Simplest, with no new per-type globals. Peacetime losses (stray hits, transports out of fuel) aren't counted. The whole-game totals are gone, but no phase asks for them. |
| B | Baselines | Keep the whole-game counters. At a conflict's start, copy every counter (about 185 more ints per faction) and show "now minus start". Keeps both figures and doubles the globals; freezing the result at the end is awkward. |

**Under option A:**
- **Units, buildings and warheads use the existing counters.**
  - A generated block, `CT_ResetCounts()`, zeroes:
    - the 71 `CT_L_*` and `CT_L_Other`
    - the 107 `CT_W_*` and `CT_W_Other`
    - `CT_UnitsLost`, `CT_BuildingsLost` and `CT_WarheadsLaunched`
    - the TEMPORARY strings `CT_LastOther` and `CT_LastOtherWarhead`
  - `CT_CountLoss` and `CT_CountLaunch` return at once when `CT_InConflict` is 0.
- **Population and cities** are absolute readings since game start (Phase 4), so they can't be gated. They use baselines instead.
  - `CT_CitiesLost` stays a recount and is **not** reset.
  - At conflict start, `CT_CheckWar()` first calls `CT_RecountCities()` so the city figure is fresh. Then it stores `CT_PopBase` = `CT_PopulationLost(SelfID)` and `CT_CitiesBase` = `CT_CitiesLost`.
  - While the conflict runs, the conflict value is the reading now minus its base.
  - At conflict end, it recounts again, then freezes the values in `CT_PopWar` and `CT_CitiesWar`, so they stop moving in peacetime.
  - The popup and the reports switch from `CT_CitiesLost` to these conflict values.
- **New saved ints per faction** (prefixed `CT_`; names frozen once built):
  - `CT_InConflict` (0/1)
  - `CT_ConflictNo` (1, 2, 3 ...)
  - `CT_ConflictStart` and `CT_ConflictEnd` (ticks)
  - `CT_PopBase`, `CT_CitiesBase`, `CT_PopWar` and `CT_CitiesWar`
  - `CT_SummaryNo` (3.4, step 5.5a)
  - Per enemy ID i = 0-9 (3.3):
    - 5 latest-report ints `CT_ER<item><i>` (items U, B, C, W, N), from step 5.4a
    - 6 start-value ints `CT_ES<item><i>` (U, B, C, W, N, P), from step 5.4b
    - 5 frozen ints `CT_EF<item><i>` (U, B, C, W, P), from step 5.4b
    - the pair flag `CT_EAtWar<i>`, from step 5.4b
    - 170 ints in all
- **Game start:** a new `CT_WarSetup()` is called last inside `CT_FactionStart()`, **after** `CT_CitySetup()` (D27: FOR BOTH holds exactly one call), so `CT_OrigCities` is already set. It registers the triggers and runs `CT_CheckWar()` once, so a map that starts at war starts its conflict at once.
- **Order inside the 1-minute timer** (`CT_Heartbeat`): `CT_CheckWar()`, then `CT_RecountCities()`, then the reports (5.4a), then the popup. That way a report never sends values from before a freeze, and the popup is current.
- **[ASSUMPTION A26] Every faction's minute timer fires in the same tick, in an unknown faction order.** The player may handle its timer before or after an enemy's report in that tick. The per-enemy rules in 3.3 must work either way.
- **[ASSUMPTION A24] Losses after a conflict ends aren't counted.** This includes damage from a missile launched in the war that lands after the ceasefire, even though the launch itself counted (D5). That's by design under option A, not a bug.

### 3.3 Enemy figures for the player

**[DECISION D25] How enemy figures reach the player.**

| Option | How | Notes |
|---|---|---|
| **A (recommended)** | **Each faction reports its own totals.** Every minute, every active faction sends its conflict totals, in war and in peace. That's 5 throws, each `PARM SelfID PARM value` with one event name per item: `"CT_RU"` units, `"CT_RB"` buildings, `"CT_RC"` cities, `"CT_RW"` warheads, `"CT_RN"` its `CT_ConflictNo`. In peace the totals are the frozen ones. Only the player's script stores them, ignoring its own (sender == SelfID). | It uses the P3-tested form, with no key arithmetic. 5 throws per faction a minute, at most 50 a minute in all. The figures are the enemy's **total** losses, from every cause and front: the same measure as the player's own. Population needs no report, because the player reads `CT_PopulationLost(ID)`. |
| B | **The player counts what it destroyed.** `on each Destroyed anything OF <enemy> ->(unit L)` in the player's script, with per-enemy counters. | A true per-pair figure: kills by the player. It misses kills by the player's allies and can't give the enemy's warheads or cities. `OF ENEMY` as a race_parm is untested, so it may need 9 triggers with literal names. |
| C | Both | Most informative, and the most code. |

**[DECISION D26] Enemy figures are totals, not per type.**
- The player's own figures are per type (D9, D14). An enemy's would be 4 totals plus population.
- Sending its ~180 per-type counters every minute in 2-value throws isn't practical.
- Recommendation: **totals for enemies.** Per-type for enemies could come later, e.g. sent once at a conflict's end, as its own decision.

**Per-pair scoping (the "per faction pair where possible" part).** The player's script keeps, per enemy ID:
- the latest reported values: 4 items plus `CT_ConflictNo` (5 ints)
- the start values, taken when the pair's war starts: i's last reported conflict number (`StartNo`), its last 4 reported items, and its population lost (6 ints)
- frozen and accumulated values for pair wars that have ended (5 ints)
- That's 160 ints in all. They are declared in every faction file (the files are identical) but used only by the player's.
  - **[ASSUMPTION A27]** Faction IDs run 0-9 on this map, matching the 10-value `Relations` rows in the save.
- **Pair flags:** 10 ints `CT_EAtWar<i>` (0/1), one per faction ID, so 170 ints in all. They are set from `CT_AtWarWith(i)` in the same loop that sets `CT_InConflict`, not from raw `ENEMIES`. Pair start and end then follow exactly the same rule as the conflict (surrender, inactive factions). Flag ints avoid bit arithmetic: no `SET_BIT` use is shipped.
- **What each report carries:**
  - Units, buildings and warheads: the gated counters. They are not reset at conflict end, so in peace they hold the last war's totals.
  - Cities: `CT_CitiesLost - CT_CitiesBase` in war, `CT_CitiesWar` in peace.
  - `CT_ConflictNo`, sent **last** of the 5.
- **[ASSUMPTION A28] One faction's 5 throws in a tick are handled in order, before the receiver's own timer handler runs in between them.** Sending `CT_RN` last keeps this safe even if not: a mixed batch (a new conflict number with old items) can only fall into the "new conflict" branch below. Every figure is also clamped at 0, since cities are a recount and can go down.
- All per-pair logic in `CT_CheckWar()` runs only when `SelfID==PlayerID`.

**Rules:**
- **When the pair's war starts** (`CT_AtWarWith(i)` becomes true), the player stores i's start values from its **last received** reports, and `CT_PopulationLost(i)` at that moment.
- **At display time**, never on arrival, so the order in which the 5 reports arrive within a tick doesn't matter:
  - If i's reported conflict number is now greater than `StartNo`, i started a new conflict since the pair's war began and reset to 0. Its figure is the reported value.
  - Otherwise it is the reported value minus the start value.
  - Either way, a stale report sent before i reset gives 0, not the old war's totals. An enemy already fighting someone else shows only its growth since this war began.
  - Population: `CT_PopulationLost(i)` now minus its start value.
- **When the pair's war ends,** the player adds i's current figures to its frozen values. They stay shown through the following peace, until the player's next conflict starts.
- **When the player's next conflict starts,** `CT_CheckWar()` works in this order, in the branch that calls `CT_ResetCounts()`:
  1. Clear the start values, the frozen values and the pair flags.
  2. Detect the new pairs against the cleared flags.
  3. Take their start values.
  - The **latest reports are never cleared.** Clearing them would set `StartNo` to 0. An enemy already at war elsewhere would then show its whole conflict total instead of its growth.
- **[ASSUMPTION A25] An enemy's figures can be off by up to a minute's losses, either way, at each end of a pair war.**
  - At the start, they can be **too low**: when the pair's war is caught by the timer, not an event, the start values may already include up to a minute of this war.
  - At the start, they can also be **too high**: a report up to a minute old includes the enemy's losses on other fronts just before this war began.
  - Population is read live while the other items come from reports, so the two use slightly different windows.
  - At the end: when the player freezes, the enemy's last report may predate its last minute of fighting (A26).
  - At the end: the pair's end is seen only by the minute timer (no Ceasefire trigger), so it can be up to a minute late.
  - Edge case: a ceasefire and a new war with the same enemy within the same minute would hide the pair's end. Unlikely, because a ceasefire lasts at least 10 minutes.
  - Waiting one or two more reports before freezing would close that gap. It would also delay the summary and add state. Recommendation: accept the tolerance in Phase 5.
- **Reports in peace** are still needed: they give the start values of an enemy that wasn't at war yet.
- **[QUESTION Q10] A pair war ends and later resumes while the player's conflict goes on (other fronts).**
  - Recommendation: **add both stretches.** The frozen values stay, and the new stretch's values (from a new baseline) are added to them. It's still the same conflict for the player.
- **[QUESTION Q11] Does a surrendered faction's script still run?** If not, it can't report after surrendering, and its last report (at most a minute old) stands. P12 checks this with the minute counter.

**[DECISION D20, revisited] Split the player's own losses by enemy.**
- Recommendation: **still no.** Unit and building losses carry no attacker (section 2). Only population could be split, through `Casualties ATTACKER`, which goes by a city's current owner.
- In a multi-front war, the player sees their own totals against each enemy's totals since that pair's war started.

### 3.4 End-of-war summary

- **When the player's conflict ends,** the player's script shows one `Message`: "War N over after M minutes".
  - Then the player's losses: units, buildings, cities, population and warheads, with the per-type list as in today's popup.
  - Then each enemy's figures from that conflict.
- **On `Game_Finished`** (shipped form), the same summary is shown if a conflict is still running.
- **The summary uses the same figure functions as the popup.** Per enemy, that's the frozen values plus the current stretch. For the player's own population and cities, it's the live reading minus the base while the conflict runs, and the frozen value after. So a `Game_Finished` in mid-conflict, before anything is frozen, still shows the right figures.
- **Minutes:** (`CT_ConflictEnd` - `CT_ConflictStart`) / `MINUTES(1)`. Integer division is shipped: `STAT("INITIAL_POPULATION", SelfID) / 4` (`Main-2/EVENTS/Cuba.txt:13`).
- **Shown once per conflict:** a player surrender can fire `Game_Finished` and end the wars, in an unknown order. A saved int `CT_SummaryNo` records the last conflict summarized; the summary is shown only while `CT_SummaryNo < CT_ConflictNo`, then set.
- **[QUESTION Q9] When one enemy leaves while the player's conflict goes on, show a short line for that pair?**
  - Recommendation: **yes, one short line** ("Ceasefire with X: their losses ..., yours so far ...").
- **Popup between wars:** "At peace. Last war (N, M minutes): ..." with the frozen figures. Before any war: "No war yet".
- **Saved-text rule (PROGRESS Rule 3):** summary text is built in a local string at display time, never saved.
- **Long text:** today's popup already shows a long one-line list with no problem (2.3, 3.3 and 4.2 tests). With many types and enemies the summary gets longer. Phase 6 owns the layout.

### 3.5 A20 (carried from Phase 4)

A20 says a surrender or annexation doesn't rewrite `REGION_ORIGINAL_OWNER`. If one did, the city recount would count captured cities as removed. Surrenders happen at 10% (section 2), so the Phase 5 tests can reach one. Every test that sees a surrender saves right after it, and I check `CT_OrigCities` and the `OriginalOwner` lines in `world.txt`.

## 4. Steps (one mechanic each, each reviewed, each tested by you)

| Step | Change | Needs |
|---|---|---|
| **5.1 Probe P12 (TEMPORARY)** | New file `Maps/Events/CasualtyTracker_P12.txt` with TEMPORARY `CT_P12*` int globals, a USE line and `CT_P12Setup()` in all 10 faction files. Per faction it records:<br>- **inside each handler:** counts of `War_Started FOR ME`, `Ceasefire FOR ME` and `Surrendered ME` events, the `CURRENT_TICK` of the last of each, and the enemy bitmask read at that moment (did relations already change?)<br>- a `Game_Finished` flag<br>- **every minute:** a minute counter (does a surrendered faction's script still run? Q11); the number of enemies by `ENEMIES(SelfID, i)` (shipped), by `GET_RELATIONS(SelfID, i)==0` (docs) and by `SIZE_OF(GET_ENEMIES(SelfID))` (shipped); the bitmask from `ENEMIES(SelfID)` (docs); and `SURRENDERED(SelfID)`; a mask of the factions with `SURRENDERED(i)==1` and one with `FACTION_ACTIVE(i)==1` (both docs-only; A23 depends on them)<br>- only if D25 = B or C: a count from `on each Destroyed anything OF ENEMY ->(unit L)` | — |
| **5.2 Conflict state** | Remove P12. Add `CT_AtWarWith(i)`, `CT_CheckWar()`, the conflict globals, `on each War_Started FOR ME` and the call from the 1-minute timer (3.1, D23 amended; no Ceasefire trigger). The trigger is registered inside `CT_FactionStart()` (D27). No reset or gate yet. The popup gains "war N, M min" or "at peace". | D23 amended, Q8, A22, A23 |
| **5.3a Reset and gate** | `CT_ResetCounts()` (generated) and the gate in the loss and launch handlers (3.2). | D24 |
| **5.3b Population and city baselines** | `CT_PopBase` / `CT_CitiesBase`, the freeze at conflict end, the timer order, and the popup switched to conflict values (3.2). | D24 |
| **5.4a Reports** | Every faction sends the 5 reports each minute; the player's script stores the latest values. Visible in the save only. | D25 |
| **5.4b Per-pair figures** | Per-enemy start values, the display rule, freezing, the Q10 rule and the clear at a new conflict; enemy figures in the popup (3.3). | D26, Q10, A25 |
| **5.5a End-of-war summary** | The summary at conflict end and on `Game_Finished`, shown once (`CT_SummaryNo`), and the peacetime popup (3.4). | — |
| **5.5b Pair line** | The short line when one enemy leaves (Q9). | Q9 = yes |

**What P12 answers:**
- Whether `War_Started FOR ME` and `Ceasefire FOR ME` parse and fire. Whether the relations have already changed inside the handler (D23). Result: War_Started yes; Ceasefire doesn't load.
- What a ceasefire does to `ENEMIES` / `GET_RELATIONS` (A22), compared with the save's `Relations` and `CeaseFire` rows.
- Whether a surrender ends the surrendering faction's wars, whether it fires `Ceasefire`, and whether its script keeps running (A23, Q11).
- Whether an expired ceasefire brings the war back, and whether `War_Started` fires again (Q8).
- Whether the ways of reading "at war" agree.
- With the `OF ENEMY` trigger: whether a faction learns of its kills of enemy units (D25 B).

**[ASSUMPTION A21] The docs-only forms parse:**
- `War_Started FOR ME` (loads, P12), `Ceasefire FOR ME` (does NOT load, P12)
- `GET_RELATIONS`, `SURRENDERED`, `FACTION_ACTIVE`
- the one-argument `ENEMIES(SelfID)`
- and, if used, `Destroyed ... OF ENEMY`

If one fails, the map won't load at all (ch15). P12 tests each once, and if loading fails I'll name the likely culprit.

## 5. Test checklists (details come with each step)

**5.1 P12** (new Conquest game as North America; a 2-3 faction setup like the 4.3 test is fine):
0. **D27 check first:** with some factions set inactive, save, then load that save. It must load with no error, and the popup must keep appearing after the load.
1. Save before the peace timer runs out (10 minutes).
2. Declare war on a neighbour, then save.
3. If possible, get a second faction at war with you (or declare it yourself), then save.
4. Agree a ceasefire with one enemy, **with the length slider at its minimum** (about 10 game minutes), then save right after.
5. Save again once that ceasefire has run out. The minimum may not be exactly 10 minutes: the DATA save shows `CeasefireTimeout 36000`, but `DEMO/world.txt:7715` has 10800. Note the length the slider shows, or save every few minutes after the ceasefire.
6. If any faction surrenders, save right after it, then once more a few minutes later (Q11; also checks A20).

I read the values and the `Relations` / `CeaseFire` rows from the saves.

**5.2:**
0. With some factions inactive, save, then load that save: it loads with no error (D27 still holds without P12).
1. Declare war: the next popup shows "war 1" with the minutes since the declaration. `CT_ConflictStart` in the save shows whether it started at once (War_Started) or at the next minute.
2. Save, reload that save: the popup still shows "war 1", and its minutes keep counting from the declaration (the conflict globals survive the save). Then make a ceasefire: within a minute the popup shows "at peace". This checks that the new triggers survive a reload (the P7 lesson); the end is caught by the timer only (D23 amended).
3. **Wait more than a minute after the popup shows "at peace"** (A30), then declare war again (on another faction, or after the ceasefire runs out): "war 2", and its minutes start again from 0.

**5.3a:**
1. Lose a few units (or launch a nuke) before any war: they aren't counted; the popup shows "at peace; units 0 ...". (A loss in peace may be hard to stage; skip it if so.)
2. In the war, units, buildings and warheads start from 0 and go up.
3. After the ceasefire, once the popup shows "at peace" (up to a minute later, D23 amended), they stop moving and keep the war's totals. A hit after that isn't counted (A24). Save then, and again a few minutes later.
4. **Wait more than a minute after the popup shows "at peace"** (A30), then start a second war: it starts again from 0.
5. Check that the first strike of a war is counted. If a first hit or launch could ever come before the war-start event, the gate would drop it.
Cities and population are not touched by 5.3a (see 5.3b): they still show whole-game values.

**5.3b** (new Conquest game as North America; save after each step):
1. Before any war, nuke your own land: the popup keeps "cities 0" and "population lost 0".
2. Declare war: cities and population lost start from 0. Strike the enemy and take some hits, ideally a city of yours pushed under 10%.
3. Ceasefire: once the popup shows "at peace" (up to a minute later), cities and population stop moving and show the war's figures. Nuke your own land again: they don't change. Save, reload that save, wait a minute: the frozen figures are the same.
4. Wait more than a minute after "at peace" (A30), then start a second war: cities and population start again from 0.
I check `CT_PopBase`, `CT_CitiesBase`, `CT_PopWar` and `CT_CitiesWar` in the saves against `CT_CitiesLost` and the city populations in the save, as in the 4.2 check.

**5.4a** (new Conquest game as North America; nothing changes on screen in this step):
1. Save once at peace after the first two minutes (reports can lag by a minute): every active faction's reports are already stored (all 0, or the faction's own figures if it is fighting someone else).
2. Start a war, fight a few minutes, then save. Reload that save, wait a minute or two, then save again.
3. Optional: let AI factions fight each other (or wait for one to), then save.
I check that the player's `CT_ER<item><ID>` values match each faction's own `CT_UnitsLost`, `CT_BuildingsLost`, cities, `CT_WarheadsLaunched` and `CT_ConflictNo` in the save, allowing for up to a minute of lag, that slot `<ID>` holds faction `<ID>`'s own figures (A31: the two PARMs are matched by position, untested for two ints), and that no other faction stores any.

**5.4b** (new Conquest game as North America; save after each step):
0. The map loads (FACTION_NAME is docs-only, A32). If it doesn't, report the error line.
1. Declare war. Within a minute or two the popup gains "; enemy <name>: units ..., buildings ..., cities ..., population lost ..., warheads launched ...", starting near 0 and growing as you hit them.
2. If possible, declare war on a second enemy that is **already at war with someone else**: its line should start near 0 (its growth since your war began), not at its whole war total.
3. Ceasefire with one enemy while the other war goes on: its line stays, frozen. If possible, resume that war later (after its ceasefire runs out): its figures continue from the frozen ones (Q10).
4. End every war: once "at peace", the enemy lines stay with their final figures. A second conflict (after more than a minute, A30) clears them and starts again.
I check the figures against each enemy's own values and `CT_ES*` / `CT_EF*` in the save, allowing a minute of lag (A25). The AI factions' `CT_ES*` / `CT_EF*` must stay 0 (player only).

**5.5a:**
1. End the war by a ceasefire: the summary appears once, with both sides' figures.
2. In another game or a later war, end it by a surrender (yours or the enemy's): the summary appears once.
3. If the game ends during a war, the summary appears too, still only once.

**5.5b:** with two enemies, make a ceasefire with one: the short line appears, and the conflict goes on.

## 6. Open items

- **[DECISION D23]** How a conflict's start and end are detected. Decided: A, hybrid; **amended after P12**: start by `War_Started FOR ME`, end by the minute check (no Ceasefire trigger).
- **[DECISION D24]** How counts are scoped. Recommendation: A, reset at conflict start and count nothing in peacetime.
- **[DECISION D25]** How enemy figures reach the player. Recommendation: A, every faction reports its totals every minute.
- **[DECISION D26]** Enemy figures are totals only. Recommendation: yes; per-type for enemies later, as its own decision.
- **[DECISION D20, revisited]** Split the player's own losses by enemy. Recommendation: still no.
- **[QUESTION Q8]** A war that resumes after a ceasefire. Decided: a new conflict. P12: an expired ceasefire stays neutral; only a new declaration resumes a war.
- **[QUESTION Q9]** A short line when one enemy leaves a running conflict. Recommendation: yes.
- **[QUESTION Q10]** A pair war that resumes within the player's conflict. Recommendation: add both stretches.
- **[QUESTION Q11]** Does a surrendered faction's script still run? Still open: P12 saw no surrender.
- **[ASSUMPTION A20]** (from Phase 4) A surrender doesn't rewrite region original owners. Checked in any test with a surrender.
- **[ASSUMPTION A21]** The docs-only forms parse. P12: all do except `Ceasefire FOR ME`.
- **[ASSUMPTION A22]** A ceasefire reads as "not at war". **TRUE (P12)**; no ceasefire mask.
- **[ASSUMPTION A23]** A surrendered faction stops counting as an enemy (via `SURRENDERED`). Still open: P12 saw no surrender; the check stays in `CT_AtWarWith`.
- **[ASSUMPTION A24]** Losses after a conflict ends aren't counted, by design.
- **[ASSUMPTION A25]** An enemy's figures can be off by up to a minute's losses, either way, at each end of a pair war. Recommendation: accept it in Phase 5.
- **[ASSUMPTION A26]** All factions' minute timers fire in the same tick, in an unknown order. The design doesn't depend on that order.
- **[ASSUMPTION A27]** Faction IDs run 0-9 on this map.
- **[ASSUMPTION A30]** (step 5.2 review) A ceasefire and a new war within the same minute are merged into one conflict, because the end is seen only by the minute timer. Fixing it needs saved per-enemy state. **Accepted as a known limit by the developer (2026-12-19).**
- **[ASSUMPTION A32]** (step 5.4b) `FACTION_NAME(id)` (docs only, ch17) loads and returns the faction's name. Fallback if not: a hardcoded name per ID for this map.
- **Known limit (step 5.4b):** an enemy whose ended pair war left all-zero figures drops off the popup in peace (shown only while at war or with a frozen figure above 0).
- **[ASSUMPTION A31]** (step 5.4a review) A throw's two PARMs reach the `->( )` captures by position. P3 sent a string and an int, so it couldn't tell position from type. The 5.4a test checks it. **HOLDS (5.4a test, 2026-12-19).**
- **[ASSUMPTION A28]** A faction's 5 reports in a tick arrive in order. `CT_RN` is sent last, so a mixed batch stays safe.
- **Carried to Phase 6:** live display vs. end-of-war summary only, or both. Phase 5 builds both in temporary form, so either choice works.

## 7. Review history

**After P12 (2026-12-18):** D23 amended (developer-approved): no Ceasefire trigger; start by `War_Started FOR ME`, end by the minute timer. A22 is true, so the ceasefire-mask fallback and `CT_CeaseMask` are dropped. Q8: an expired ceasefire stays neutral. A23 and Q11 stay open (no surrender in P12). Sections 2-6 updated to match.

**In-game finding (2026-12-18, P12 load):** `on each Ceasefire FOR ME` does **not** load: "(Maps/Events/CasualtyTracker_P12.txt, 193) variable Ceasefire not defined", in a 3-faction and a 10-faction game.
- `CEASEFIRE` is in ICBM.exe's event keyword table, next to `WAR_STARTED`, but the trigger parser doesn't accept it in this form. No shipped or Workshop script uses it.
- The trigger was removed from P12. A ceasefire is now seen only by P12's minute sample.
- **Affected here:** D23 option A (the hybrid uses this trigger), the A22 fallback (its ceasefire mask is set by it), and the 5.1 row ("Ceasefire FOR ME" counts). They stand as written until the P12 results; the change is raised as a decision (D23 amendment) then.

**Independent round 3 (2026-12-18, the last under the workflow's cap; these fixes were applied and not re-reviewed).** 12 citations and the counter counts were confirmed. Its findings, now worked in:
- **Bug:** clearing the latest reports at a new conflict would make an enemy already at war elsewhere show its whole conflict total. Only the start values, the frozen values and the pair flags are cleared now, in a fixed order.
- Pair flags follow `CT_AtWarWith(i)`, not raw `ENEMIES`. They are 10 flag ints, because no `SET_BIT` use is shipped.
- A28 (report order): `CT_RN` is sent last, and every figure is clamped at 0.
- A25 now says the error can go either way.
- The summary uses the popup's figure functions, so `Game_Finished` in mid-conflict is right. Integer division is cited.
- `FACTION_ACTIVE` was added to A21 and to P12. P12 also reads `SURRENDERED(i)` for the other factions.
- Every new saved int is named in 3.2, with the step each one arrives in (170 per-enemy ints).
- Nits: frozen figures stay shown through peace, report contents are defined, per-pair logic only runs for the player, A27 (IDs 0-9), and the same-minute ceasefire edge case.

**Independent round 2 (2026-12-18).** Every citation was confirmed again; ch16 was re-checked. Its findings, now worked in:
- **Bug:** the per-enemy baseline rule couldn't be computed: it needed a future report and an at-peace flag the reports don't carry. It now stores `StartNo` and the start values, and decides at display time. A stale report gives 0. The storage is now 160 ints.
- **Bug:** the plan claimed nothing is lost at a pair war's end, which contradicted freezing at once. The claim is gone; the gap is A25, with the option of waiting for later reports.
- Per-enemy state is cleared when the next conflict starts.
- The summary is shown once per conflict (`CT_SummaryNo`).
- The ceasefire-mask fallback also needs expiry detection, because only one `War_Started` is thrown per war (ch16).
- The timer order inside `CT_Heartbeat` is fixed, and A26 covers the cross-faction order.
- Tests: reload checks in 5.2 and 5.4a, a surrender case in 5.5a, and an ended-then-resumed pair war in 5.4b.
- `CT_AtWarWith` skips itself and inactive factions, and a faction that has itself surrendered ends its conflict.
- Nits applied: the throw citation is scoped to its PARM syntax, step 5.3 is split into 5.3a and 5.3b, reports are compared at display time, and the late population baseline is noted.

**Independent round 1 (2026-12-18).** Every [GAME] and [SAVE] citation was confirmed. Its findings, now worked in:
- **Bug:** nothing showed that a ceasefire clears `ENEMIES`. The save keeps a separate `CeaseFire` row. Fixed by adding A22, a P12 check, and a named fallback (a ceasefire mask).
- **Bug:** a "first report after the war starts" baseline dropped up to a minute of enemy losses. Fixed by reporting `CT_ConflictNo` and using baseline 0 or the last earlier report.
- Reports now run every minute in peace too, so the last minute of a war isn't lost.
- `CT_CheckWar` recounts cities before setting the base and freezing. `CT_WarSetup` is ordered after `CT_CitySetup`.
- The per-enemy storage was sized, including frozen population. The bitscale uses `ENEMIES(SelfID)` plus `GET_BIT`, like the shipped ALLIES pattern.
- Report keys now use one event name per item, so no `/` or `%` is needed. The player's own reports are ignored.
- Added Q10 (a pair war that resumes), A23 (surrender) with `SURRENDERED`, Q11 (does a surrendered script run), D26 (totals only for enemies) and A24 (late hits).
- P12 now records the relations inside the event handlers.
- The war settings were corrected: CeasefireTimeout 36000 from the save, a ceasefire length chosen on a slider, and a surrender threshold of 0.1 in every local save.
- The P12 test sets the ceasefire slider to its minimum.
- Steps 5.4 and 5.5 were split.
- The shipped `War_Started BETWEEN ME` was cited.
- The reset contents and the switch to conflict values in the popup were spelled out.
