# Phase 4 plan: population lost and cities lost

Date: 2026-12-18. Status: **APPROVED by the developer as written (2026-12-18): D18-D22 and Q7 take the recommended options (recorded in CLAUDE.md). No Phase 4 code has been written yet.** It had two independent review rounds; their findings are worked in (see section 7).

Source tags, as in the earlier plans: [GAME] shipped game file, [DOCS] icbm-mod.com, [TESTED] seen in-game by our probes, [SAVE] read from a save file.

## 1. Goal

Each faction tracks, for the whole game (scoping to a war is Phase 5):
- **population lost:** people killed in the faction's own starting territory (D6)
- **cities lost:** its own category, apart from units and buildings (D4). Cities never fire `Destroyed` (D11), so this needs another source.

Captures are not losses (D7). Phase 4 is done when the population count is plausible against what the game shows after a strike.

## 2. What we know

**Population per faction**
- `STAT(name, faction)` returns an int. Its faction stats include `POPULATION`, `ORIGINAL_POPULATION`, `INITIAL_POPULATION` and `INITIAL_ORIGINAL_POPULATION` (ch17 "STAT") [DOCS].
- The game ships `GetFactionTrueCasualties(ID)` = `STAT("INITIAL_ORIGINAL_POPULATION", ID) - STAT("ORIGINAL_POPULATION", ID)` (`Scenario/LIB/Common.txt:5-7`) [GAME].
- **What P5 showed** [TESTED]: `POPULATION` follows territory both ways, while `ORIGINAL_POPULATION` ignored captures (Central/South Asia and Asia Pacific).
- **What P5 did not show:** that deaths in a starting region now held by someone else still count for the original owner. Ch17 defines it that way ("current, in originally owned regions") [DOCS]. The optional 4.2 sub-case checks it. (PROGRESS.md's P7 note states it as observed; that part was an inference, and PROGRESS will be corrected.)
- **The values are counts of people:**
  - Main-10 fails a mission at `>= 1000000` casualties (`Main-10/EVENTS/United States.txt:72`). That file uses its own region version of `GetFactionCasualties` (lines 8-20), summed over regions by `REGION_ORIGINAL_OWNER` [GAME].
  - Saves store each city as `original;name;current;x;y`, e.g. `7676654;Riyadh;7676654` [SAVE].
- **Size:** the 520 cities of the default map hold 1,566,865,429 people in all [SAVE]. That fits a 32-bit int (limit 2,147,483,647), but `population * 100` does not: Tokyo starts at about 39 million. **[ASSUMPTION A15]** An int is 32-bit (inferred; not documented).

**Cities**
- City functions (ch17, "Units: state") [DOCS]:
  - `POPULATION(city)`: current population, int
  - `ORIGINAL_POPULATION(city)`: population at game start, int
  - `POPULATION_PERCENT(city)`: 0-100, float; shipped in `Main-2/EVENTS/Cuba.txt:9` [GAME]
- **Cities don't reach 0 in practice.** Across all 31 local saves, including several long wars [SAVE]:
  - no city is ever at 0, and none is below 1%
  - the lowest is Baghdad at 3.4%; next come cities at 40-47%
  - no city ever rises above its original population
  - Ch17 also says "Cities are never killed" (KILL).
- **City owners:**
  - `Select CITIES OWNER==SelfID INTO FoundUnits` is shipped (`Main-2/EVENTS/Cuba.txt:199`) [GAME]. Ch17 says SELECT is expensive ("Don't run it every tick") and that "Cities in destroyed regions are skipped" [DOCS].
  - **Original owner:** `REGION_ORIGINAL_OWNER(region)` is shipped (`Main-10/EVENTS/United States.txt:14`, `Scenario/LIB/Invasion_ext.txt:283`) [GAME]. With `REGION_ID(unit)` (shipped on a city: `Scenario/LIB/Invasion.txt:116`, `Invasion_ext.txt:480`), `REGION_ORIGINAL_OWNER(REGION_ID(City))` gives a city's original owner using shipped forms only, if a city's original owner is always its region's.
    - The saves agree: a city gets its own `OriginalOwner N` line only after changing hands, and a fresh game (AUTO1) has none [SAVE].
    - On the default map every region starts owned, 15 per faction (`Maps/EarthRRUltraV3.virtual/V7_default.txt`) [GAME].
    - **[ASSUMPTION A17]** Other maps and fewer-faction setups start every city owned too. Not verified.
  - `REGION_OWNER` returns -1 "if there is no such region" (ch17) [DOCS], which may tell us when a region has been destroyed.
- **City events:**
  - Ch16 documents no event for a city being destroyed or emptied. This is absence of evidence, not a statement in ch16.
  - Related events:
    - `ON EACH (Damaged ANY "VirtualCity")` is shipped (`Main-2/EVENTS/United States.txt:60`) [GAME].
    - `Region_Destroyed` ("a region is totally destroyed and removed from the game") is docs only.
    - `Casualties <city> [KILLED ->(int)] [ATTACKER faction]` is docs only. It is sent to the city's **current** owner.
    - `Population [OF faction] LESS n` (whole-faction percentage) is shipped (`Main-11/EVENTS/China.txt:7`) [GAME].
  - A wiped-out city didn't fire `Destroyed` in the 2.3 test [TESTED] (D11).
- **Global sets** are shipped: `def set MyInitialRegions = FACTION_REGIONS(SelfID)` (`Main-10/EVENTS/China.txt:14`), and `def set InitialBases` filled at runtime (`Main-10/EVENTS/American Aligned Nations.txt:7`, `Common African.txt:9`) [GAME]. Whether our saves keep them is untested. A large set could also hit the ~100-character saved-text limit (Rule 3 in PROGRESS).

**Attribution (who killed whom)**
- No per-attacker population stat exists.
- `Casualties ... ATTACKER <faction>` filters by attacker. But the docs show no way to read the attacker inside the handler, and the event goes by the city's **current** owner, not the original one [DOCS].
- `Exploded <missile> IN <region/faction> BY <faction>` gives who fired and where, but not how many died [DOCS].

## 3. Design

### 3.1 Population lost

Read it when needed: `STAT("INITIAL_ORIGINAL_POPULATION", SelfID) - STAT("ORIGINAL_POPULATION", SelfID)`, the same as the shipped `GetFactionTrueCasualties`.
- This adds **no saved state**. A reload stays correct because nothing is counted.
- It is computed in the popup and, later, in the Phase 6 display.
- **[ASSUMPTION A18]** `INITIAL_ORIGINAL_POPULATION` stays constant all game. Suppose a destroyed ("removed") region dropped out of both terms. Its deaths would vanish from the count, which could then go down. P11 logs both terms every minute to check.

**[DECISION D18] How to show it.** Raw people ("population lost 1234567"), or rounded to thousands or millions ("1.2M")?
- **Recommendation:** raw people in the temporary popup, so the test can compare exact values. Rounding belongs to Phase 6.

### 3.2 Cities lost

**[DECISION D19] What makes a city "lost"?** Captures never count (D7). The saves show that no city has ever reached 0 (section 2), so "population 0" would count almost nothing.

| Option | Rule | Notes |
|---|---|---|
| **A (recommended)** | Its population falls **below a threshold**, plus every city in a region that is destroyed and removed | The threshold is your pick: **10%** is the suggestion. The lowest city seen in real wars is 3.4%; most damaged cities stay at 40-99%. The test is `POPULATION_PERCENT(c) < 10`: a float compare with no overflow risk. It is shipped with a city name (Cuba.txt:9); on a unit variable it is docs-only (A16). |
| B | Only cities whose region is destroyed and removed | Strictest. A region may never be fully removed in normal play. |
| C | Population exactly 0 | Matches "wiped out" literally, but the evidence says it never happens. |

**[QUESTION Q7] Whose loss is it?** For a city captured first and destroyed later, the recommendation is the **original owner**, the same rule as `ORIGINAL_POPULATION`. (Q7, because Q6 is already used in FEASIBILITY.md.)

**[DECISION D21] How each faction finds its original cities.**
- **A (recommended):** a recount with no saved set. Each minute:
  1. Select all cities into a local set. SELECT requires a filter expression (ch17), so the form is an always-true filter such as `Select CITIES POPULATION>=0 INTO S`. **[ASSUMPTION A19]** No shipped file uses an always-true filter; P11 probes it.
  2. `ForEach unit C in S`, keep those whose region's original owner is us: `REGION_ORIGINAL_OWNER(REGION_ID(C))==SelfID`.
     - ForEach over a SELECTed set of cities is shipped: `Main-2/EVENTS/Cuba.txt:196-201`.
     - The region-ID form of `REGION_ORIGINAL_OWNER` is shipped (`Main-10/EVENTS/United States.txt:14`), and so is `REGION_ID` on a city unit (`Scenario/LIB/Invasion.txt:116`).
     - P11 also tries the filter inside SELECT once, as a cross-check: `Select CITIES REGION_ORIGINAL_OWNER(REGION_ID)==SelfID INTO S`, with a bare `REGION_ID`, because inside the expression SELECT's own names win (ch17). That form is docs-only.
  3. Count those under the D19 threshold.
  - **Cities in removed regions:** SELECT skips them, and `Region_Destroyed` can't help. It is a common event with no capture, so a handler can't tell which region went, and `OF` may mean the current owner.
    - So each faction saves **one int at game start**, `CT_OrigCities`: its number of original cities, set from FOR BOTH (not a first-minute sample).
    - Each minute, cities in removed regions = `CT_OrigCities` minus the current count from step 2.
    - That is one int, not a set, so there is no saved-text risk.
  - The cost is one SELECT per faction per minute: 10 a minute in all, all on the same tick. That is well within ch17's guidance ("a 5-30 second TICK is typical").
  - **Regions may never actually be removed in play.** SAVE14 and other saves still hold all 520 cities after the 2.3 test's "region completely destroyed". If so, the removed-region part of D19 A simply stays 0, and option B would count nothing.
- B: snapshot each faction's cities into a global set at game start (or its regions, with `FACTION_REGIONS(SelfID)` as in `Main-10/EVENTS/China.txt:14`, then `REGION_CITIES` each minute), then check that set each minute. This needs no SELECT after the start, but the set must survive saving (**[ASSUMPTION A13]**, with the save-text-length risk above) and reading a city in a removed region (**[ASSUMPTION A14]**).

**Counting rules either way:**
- The count is **recomputed**, not incremented, into the existing `CT_CitiesLost`.
  - A city is never counted twice.
  - A reload stays correct.
  - The global keeps its name, so saves stay valid. A comment will say it is now a recount.
- The recount runs for **every** faction from the 1-minute timer, before the `SelfID==PlayerID` gate in `CT_Heartbeat`, so AI factions are counted too and the popup shows the fresh value.
- The old `T=="VirtualCity"` branch in `CT_CountLoss` never fires (D11). It can't add to the recount because the recount overwrites the value. Removing it would be a separate cleanup, outside this phase.
- **[DECISION D22]** Recount on the timer (recommended: simple, at most a minute late), or event-driven on `Damaged ANY "VirtualCity"` (shipped). The event-driven version could fire very often during a strike.

### 3.3 Attribution to an enemy (D6: optional)

**[DECISION D20]** Attributing deaths per enemy, or leaving it out.
- **A (recommended):** leave it out of Phase 4. The `Casualties` event goes by a city's *current* owner, which contradicts the original-owner rule of 3.1 and Q7. P11 records whether `Casualties` fires at all, and whether a variant filtered to one enemy (`ATTACKER` <faction name>) fires, and Phase 5 (faction pairs) can revisit it.
- B: build it now. That means one `Casualties` trigger per possible attacker, 9 per faction (about 90 more triggers), docs-only, and with the owner mismatch above.

## 4. Steps (one mechanic each, each reviewed, each tested by you)

| Step | Change | Needs |
|---|---|---|
| **4.1 Probe P11 (TEMPORARY)** | About 15 TEMPORARY int globals in all 10 faction files, plus a probe file. Per faction, every minute, store:<br>- `ORIGINAL_POPULATION`, `INITIAL_ORIGINAL_POPULATION`, `POPULATION`<br>- the start count of original cities (set from FOR BOTH), and the current D21 A count (the step 1-2 forms above)<br>- the count from the in-SELECT filter form, as a cross-check<br>- the all-owners city total: a drop below 520 shows region removal directly<br>- how many original cities are below 50%, 25%, 10% and 1%, plus the lowest `POPULATION_PERCENT`, stored in an int (float to int truncates, ch15, so anything under 1% reads as 0; the <1% count covers that)<br>- the sum of `ORIGINAL_POPULATION(city)` over them, to compare with `INITIAL_ORIGINAL_POPULATION`<br>- the number of our original cities now owned by someone else (the capture flag)<br>- a count of `Region_Destroyed ANY OF SelfID` events (docs only; probes what OF means; built as `ANY OF ME`, the shipped form, Main-2/EVENTS/Soviet Union.txt:106)<br>- a sum of KILLED from `on each Casualties anything KILLED ->(int N)`, plus a second sum from the same trigger with `ATTACKER` set to one named enemy (both docs only; this shows whether the event fires and whether the ATTACKER filter narrows it) | — |
| **4.2 Population lost** | Remove P11 (faction files restored, as for P10) and add "population lost N" to the popup (3.1). | D18, A18 from P11 |
| **4.3 Cities lost** | Recount each faction's lost cities every minute into `CT_CitiesLost` (3.2). | D19, D21, D22, Q7, and P11's region-destroyed results |
| (4.4 Attribution) | Only if D20 = B. | D20 |

**What P11 answers:**
- The D21 A count works: the per-faction city counts add up to 520 on the default map, about 52 each.
- Whether the city sums match `INITIAL_ORIGINAL_POPULATION`, i.e. population lives only in cities.
- A18: whether the two STAT terms behave as expected, including after a region is destroyed.
- What can still be read after a region is destroyed or removed (D19 A and B).
- How low cities really go (the D19 threshold).
- Whether `Casualties` fires, and whether its `ATTACKER` filter narrows it (D20). The `Casualties` sum only matches the STAT difference for a faction with no captures.

Using an always-true `SELECT`, the in-SELECT filter, `POPULATION(unit)`, `ORIGINAL_POPULATION(unit)` and `POPULATION_PERCENT(unit)` in P11 also tests each of them once: **[ASSUMPTION A16]**, these have no shipped use in this form or no test yet.

## 5. Test checklists (details come with each step)

**4.1 P11** (new Conquest game):
1. Save at the start.
2. Nuke one of your own cities several times, as hard as you can, then save. Cities don't seem to go below a few percent; that's expected, and the probe records how low it got.
3. If possible, destroy a whole region, then save. It may never be removed from the game (earlier saves suggest so); the probe's city total tells us either way.
4. Reload the last save, wait a minute, then save again.

I read the values from the saves.

**4.2:**
1. Note your faction's population figure at game start.
2. Strike your own territory before any region has changed hands, then pause.
3. "Population lost" should match the drop in the game's figure, to the precision the game displays. Read both at the same moment: the popup updates once a minute.
4. With captures, the in-game figure follows current territory and won't match. That's by design: ours counts the original territory.
5. I also check the value exactly from the save: the sum of (original - current) over your original cities in `world.txt` should equal the STAT difference, if P11 confirms that population lives only in cities.
6. Optional sub-case: let a region of yours be captured, strike it, and check that "population lost" still rises.

**4.3:**
- Push one of your cities below the D19 threshold: the count goes to 1.
- Capture an enemy city: no change.
- If an enemy captures one of your cities and then destroys it, it still counts for you (Q7). This is hard to stage with the AI; it can be skipped and marked untested.
- I also read the AI factions' `CT_CitiesLost` from the save, since the recount runs for every faction.

## 6. Open items

- **[DECISION D18]** How population lost is shown in the temporary popup. Recommendation: raw people.
- **[DECISION D19]** What makes a city lost. Recommendation: A, below 10% (your threshold), plus cities in removed regions.
- **[DECISION D20]** Attribution per enemy. Recommendation: A, out of Phase 4.
- **[DECISION D21]** How each faction finds its original cities. Recommendation: A, a per-minute SELECT plus `REGION_ORIGINAL_OWNER`, with no saved set.
- **[DECISION D22]** Recount on the timer or on city damage. Recommendation: timer.
- **[QUESTION Q7]** Who loses a captured-then-destroyed city. Recommendation: the original owner.
- **[ASSUMPTION A13/A14]** Only relevant if D21 = B: a saved set survives save and load, and a city in a removed region can still be read.
- **[ASSUMPTION A15]** An int is 32-bit. Never multiply a population by 100.
- **[ASSUMPTION A16]** Several constructs have no shipped use in this form or no test yet. P11 uses each once.
- **[ASSUMPTION A17]** Every city starts owned by its region's original owner on maps other than the default too.
- **[ASSUMPTION A18]** `INITIAL_ORIGINAL_POPULATION` is constant, even when a region is removed.
- **[ASSUMPTION A19]** An always-true SELECT filter (`POPULATION>=0`) selects every city. P11 probes it.

## 7. Review history

Independent round 2 (2026-12-18) confirmed every citation and number. Its findings, now worked in:
- Removed regions now have a method: a start count `CT_OrigCities` minus the current count, instead of `Region_Destroyed`, which can't identify the region.
- The SELECT form is specified: an always-true filter (A19), then the shipped ForEach form with the shipped `REGION_ORIGINAL_OWNER(REGION_ID(C))`.
- The 4.2 claim and test were made consistent, with an exact pass criterion, a save cross-check, and an optional capture sub-case.
- The D19 test is now `POPULATION_PERCENT < 10`, and lowest-percent is stored as an int (truncation, ch15).
- The P11 scope, its trigger forms, the capture flag, the all-owners city total, and a 4.3 AI check were added. The FACTION_REGIONS variant was listed under D21 B.

Independent round 1 (2026-12-18) checked every citation; all are correct. Its findings, now worked in:
- **Cities never reach 0 in 31 saves**, so the population-0 rule became option C and a threshold is now the recommendation.
- `REGION_ORIGINAL_OWNER` is shipped and accepts a unit, so D21 A needs no saved set.
- Global sets are shipped, not docs-only. The saved-text-length risk is noted.
- The absence of a city event is absence of evidence; the city events above were added.
- `Casualties` goes by current owner. This skews the comparison with the STAT difference and works against D20 B.
- A18 was added (constant initial population), with a city-sum check.
- The P5 tag was corrected: captures are ignored [TESTED]; deaths in captured regions [DOCS].
- The 4.2 test now names which figure to compare and requires a capture-free faction.
- `CT_CitiesLost` recount details were added (order before the player gate, the dead branch).
- The int-size facts were corrected (the world total fits; ×100 does not).
- Q6 was renamed to Q7, and the lowest percent is stored as an int.
- Its save-compatibility point is left out: tests always use new games (developer, 2026-12-18).
  - The one functional point is kept: under D21 A the only start-of-game snapshot is one saved int (`CT_OrigCities`). FOR BOTH doesn't re-run on load (P7, and the Phase 3 reload test), and P11's reload step checks it.

Independent round 3 (2026-12-18, the final round under the workflow's cap) confirmed every newly added citation and syntax form. Its 4 should-fix items (a stale snapshot sentence, the unprobed ATTACKER, mixed shipped/docs forms, the unwritten in-SELECT form) and 1 nit (the reading of <1%) were applied and not re-reviewed.
