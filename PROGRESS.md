# PROGRESS

## Current phase
**Session wrap-up (2026-12-19). Stopped at a clean gate: step 5.4b is built, reviewed and committed, and waits for the developer's in-game test. Nothing is half-done.**
- **Done this session (2026-12-18/19):** steps 5.2 (conflict state), 5.3a (reset and gate), 5.3b (population and city baselines) and 5.4a (reports) were built, reviewed, tested in-game by the developer and PASSED. Step 5.4b (per-enemy figures) is built and reviewed, not yet tested. A30 was accepted by the developer (CLAUDE.md).
- **Open items, verbatim:**
  - [ASSUMPTION A32] `FACTION_NAME(id)` (docs only, ch17) loads and returns the faction's name. Untested; the 5.4b test is the first load.
  - [ASSUMPTION A23] A surrendered faction stops counting as an enemy (via `SURRENDERED`). Untested: no surrender seen yet.
  - [QUESTION Q11] Does a surrendered faction's script still run? Untested.
  - [ASSUMPTION A20] A surrender doesn't rewrite region original owners. Untested.
  - [ASSUMPTION A25] An enemy's figures can be off by up to a minute's losses at each end of a pair war (accepted in the plan).
  - [DECISION] Live display vs end-of-war summary: open, needed by Phase 6.
  - Possible later [QUESTION]: shrink the end-of-war window with a faster CT_CheckWar timer (about 24 losses in about 51 s in the 5.3a test).
- **Known rough edges:**
  - an enemy with all-zero frozen figures drops off the popup in peace
  - a very long popup with many enemies may be cut off on screen (Phase 6)
  - the city figure is net (a recovering city hides a lost one)
  - the dead `CT_CitiesLost++` branch in `CT_CountLoss` (cleanup later)

**Phase 5: step 5.4b (per-enemy figures) BUILT, REVIEWED and COMMITTED (74ce6f0, 2026-12-19), AWAITING the developer's in-game test (PHASE5_PLAN.md section 5, 5.4b). Do not start 5.5a until the developer reports the results and gives the go-ahead (given for 5.4b on 2026-12-19).**
- **Step 5.4b (D26, Q10, A25):**
  - Faction files (all 10 identical, CRLF): 120 new saved ints, used by the player only. `CT_ES<U,B,C,W,N,P><i>` (start values), `CT_EF<U,B,C,W,P><i>` (frozen values), `CT_EAtWar<i>` (pair flags).
  - `CT_Pair<i>()` (generated, one per ID):
    - **Pair start:** flag 1, start values from the latest `CT_ER*` reports (N = StartNo), population from `CT_PopulationLost(i)`.
    - **Pair end:** adds the current stretch to the frozen values (Q10), then flag 0.
  - `CT_ClearPairs()` runs at the player's conflict start. `CT_UpdatePairs()` runs at the end of every `CT_CheckWar` call. Both are player only.
  - **Display rule** (`CT_EnemyNow`, `CT_EnemyPopNow`), applied at display time: report minus start, or the report itself if the enemy's conflict number rose; clamped at 0. Population is live minus start.
  - **Popup:** appends "; enemy <FACTION_NAME(i)>: units, buildings, cities, population lost, warheads launched" for each enemy at war now or with a frozen figure above 0.
  - **[ASSUMPTION A32]:** `FACTION_NAME(id)` (docs only, ch17) loads. Fallback: a hardcoded name per ID.
  - **Known limit:** an enemy whose ended pair war left all-zero figures drops off the popup in peace. A very long popup (many enemies) may be cut off on screen; that is for Phase 6.
  - **Review:** self-review plus 2 independent rounds, with no bugs. Round 1 nits: `ESum` no longer adds raw population (int overflow), and a checklist line that the AI blocks stay 0. Round 2: nothing (index correctness, nesting and names checked by script).
  - **Test asked for:** PHASE5_PLAN.md section 5, 5.4b.

**Step 5.4a (reports) TESTED and PASSED (2026-12-19).**
- **5.4a test (new Conquest game as North America, all 10 factions active). Saves: SAVE1 (0), SAVE2 (36004), SAVE3 (38199), SAVE4 (66049), SAVE5 = DATA (75771). Each faction's own values were compared with the player's `CT_ER<item><ID>` slots by a throwaway script.**
  - **Wars seen:** NA vs Central America (36005, War_Started; ended 75601, so the popup shows "at peace" with the war's 6 buildings frozen). AI wars: Middle East-North Africa vs Sub-Saharan Africa (36700), Russia vs East Asia (49904), Central America vs South America (72124).
  - **Reports stored and correct: PASS.** At SAVE4 and SAVE5 every faction's slot equals its own units, buildings, cities, warheads and conflict number. The exceptions are a few off by one (East Asia buildings 4 vs 3 at SAVE4; Sub-Saharan Africa units 16 vs 15, 19 vs 18), which is the allowed minute of lag. AI-vs-AI wars are reported too.
  - **A31 HOLDS:** the two int PARMs arrive by position. Russia's 24/8 sit in slot 4 and East Asia's in slot 5, and conflict numbers sit in the N slots. Nothing is swapped.
  - **Only the player stores:** the AI blocks hold no `CT_ER` values. The player's own slot (0) stays 0, so its own reports are ignored.
  - **Lag as expected:** SAVE3 (38199), 2,194 ticks after the war started, still had all slots 0, because the next minute tick (39601) hadn't come yet.
  - **Reload:** not visible in the saves. The developer reported no load errors, and the slots kept updating to SAVE5.
- **Step 5.4a (BUILT and COMMITTED in 56ab398, 2026-12-19):**
  - Faction files (all 10 identical, CRLF) gain 50 saved ints `CT_ER<item><ID>`: items U, B, C, W, N; IDs 0-9.
  - `CT_SendReports()`: every faction, from `CT_Heartbeat` after `CT_CheckWar` and `CT_RecountCities`, throws "CT_RU" (units), "CT_RB" (buildings), "CT_RC" (`CT_WarCities()`), "CT_RW" (warheads) and, last, "CT_RN" (`CT_ConflictNo`). Each is `PARM SelfID PARM value globally`, the P3 form (906b150:32).
  - `CT_ReportSetup()` registers `on each "CT_R*" ->(int ID) ->(int V)` in every faction, inside `CT_FactionStart()` after `CT_WarSetup()` (D27). `CT_KeepReport()` lets only the player's script store, and never its own report. Generated `CT_GotR*` blocks store by ID.
  - Nothing changes on screen. I read the stored values from the save.
  - **[ASSUMPTION A31]:** a throw's two PARMs reach the captures by position. P3 used a string and an int, so position vs type wasn't proven. The test checks that slot `<ID>` holds faction `<ID>`'s figures.
  - **Review:** self-review plus 1 independent round, with nothing material. The 50 names were checked by script, and the files are byte-identical and CRLF. Its 2 nits (A31 recorded, checklist timing) were applied and not re-reviewed.
  - **Test asked for:** PHASE5_PLAN.md section 5, 5.4a.

**Step 5.3b (population and city baselines) TESTED and PASSED (2026-12-19).**
- **5.3b test (new Conquest game as North America). Saves: SAVE1 (22269), SAVE2 (58504), SAVE3 (113180), QUICK1/QUICK2 (141341, a quicksave and its reload), AUTO3, AUTO1, AUTO2, SAVE4 (295905), SAVE5 (314322), SAVE6 = DATA (320844).**
  - **Check method:** NA's population lost = the sum of (initial - current) over the first 52 lines of the save's `Cities` / `WithInitial` list (NA's group; the other cities in that slice had no losses). The cities under 10% were counted from the same lines. Each figure below matched **exactly**.
  - **Step 1, peace: PASS.** At SAVE2 NA had lost 517,527 people to its own nukes, and `CT_PopWar` / `CT_CitiesWar` are 0, so the popup shows 0.
  - **Step 2, war 1 start: PASS.** It started at 58505, one tick after SAVE2. `CT_PopBase` 517527 = the pre-war loss, `CT_CitiesBase` 0. During the war Calgary went to 0 (`CT_CitiesLost` 1).
  - **Step 3, end and freeze: PASS.** The conflict ended at 295201, a minute tick. `CT_PopWar` 1375679 = 1,893,206 (SAVE4) - 517,527, and `CT_CitiesWar` 1. The first screenshot shows exactly "at peace; ... cities 1 ... population lost 1375679", and warheads frozen at 18.
  - **Self-nuke in peace: PASS.** At SAVE5 NA had lost 2,651,721 people (Winnipeg 758,515 down to 0), and `CT_CitiesLost` was 2. The frozen 1375679 / 1 didn't move.
  - **Step 4, war 2: PASS.** It started at 314323, one tick after SAVE5 and about 5 minutes after "at peace". `CT_PopBase` 2651721 and `CT_CitiesBase` 2 match the save. The second screenshot shows "war 2, 1 min; units 0, buildings 0, cities 0 ... population lost 0; warheads launched 3".
  - **Reload:** QUICK2 (a reload of QUICK1, during war 1) keeps every value. No reload after the freeze is visible in the saves (checklist step 3's reload). The developer reported "Saves ready" with no load errors.
- **Step 5.3b (D24 A):**
  - Faction files (all 10 identical, CRLF) gain saved ints `CT_PopBase`, `CT_CitiesBase`, `CT_PopWar` and `CT_CitiesWar`.
  - `CT_WarPop()` / `CT_WarCities()`: now minus the base while a conflict runs, the frozen value in peace (0 before any war), clamped at 0.
  - `CT_CheckWar`: at the start it recounts cities, then stores the bases and zeroes the frozen values. At the end it recounts, then freezes both values (while `CT_InConflict` is still 1), then ends the conflict.
  - The popup's "cities" and "population lost" are now conflict values. Timer order unchanged: CheckWar, recount, popup.
  - **Known limit:** the city figure is net, so a city that recovers above 10% during a war hides one lost in it (rare).
  - **Review:** self-review plus 1 independent round, with no bugs. Its 3 nits (the comment above, 2 plan-text fixes including a reload check in the 5.3b test) were applied and not re-reviewed. Left for a later cleanup step: the dead `CT_CitiesLost++` branch in `CT_CountLoss` (D11; harmless, because CheckWar recounts before it reads).
  - **Test asked for:** PHASE5_PLAN.md section 5, 5.3b.

**Step 5.3a (reset and gate) TESTED and PASSED (2026-12-19). A30 accepted by the developer (CLAUDE.md).**
- **5.3a test (new Conquest game as North America). Saves: SAVE1 (Time 0), SAVE2 (26052), AUTO1, SAVE3 (58014), SAVE4 (68967), AUTO2, SAVE5 (87804), SAVE6 (105684), SAVE7 (123167), SAVE8 (138065) = DATA. Read with a throwaway script.**
  - **Developer's report:** loading works and keeps the values; the second war resets them; nuking your own land raises population lost outside a war (expected until 5.3b).
  - **Step 1, gate in peace: PASS.** NA has units, buildings and warheads 0 at SAVE3 (58014), after its self-nuke in peace, so the peacetime launch wasn't counted. Every faction that is not in a conflict has all counters at 0 in every save. In the 5.2 test, peaceful Russia and East Asia had losses.
  - **Step 2, war 1 (NA vs Central America): PASS.** It started at 58999, a War_Started tick (not a minute tick). The counts go up from 0: NA has 35 units at SAVE4 and 80 units / 5 buildings at SAVE5.
  - **Step 3, ceasefire: PASS.** The CeaseFire expiry is 122955, so the ceasefire was at 86955. NA's conflict ended at 90001, the next minute tick, about 51 s later.
    - In that window NA's count rose from 80 units (SAVE5, already after the ceasefire) to 104 units and 6 buildings. That is the known end-of-war window (D23 amended), not a gate bug: SAVE6 and SAVE7 then stay frozen at 104/6.
    - Note for later: the window can hold a noticeable number of losses (about 24 here). A faster `CT_CheckWar` timer would shrink it. Not raised as a decision yet.
  - **Step 4, war 2: PASS.** NA declared war on CA again at 123556, about 10 s after the ceasefire expired (122955) and well over a minute after "at peace". `CT_ConflictNo` is 2, and the counters were reset: SAVE8 has units 1 (Army_Division), buildings 1 (Security_Checkpoint). That matches the screenshot ("war 2, 3 min; units 1, buildings 1 ...").
  - **Overlapping wars:** Central America stayed in conflict 1 throughout, because its war with South America (from 83293) went on past its ceasefire with NA. One conflict, as planned. East Asia and Asia Pacific started their first conflict at 137462.
  - **Step 5 (first strike counted): not determinable** from the saves. Nothing points to a dropped first strike.
  - **Reload:** the developer says loading keeps the values. This also closes the 5.2 reload question.
- **Step 5.3a (BUILT and COMMITTED in 0d3bbeb, 2026-12-19):**
  - New generated block `CT_ResetCounts()` zeroes the 71 `CT_L_*` + `CT_L_Other`, the 107 `CT_W_*` + `CT_W_Other`, `CT_UnitsLost`, `CT_BuildingsLost` and `CT_WarheadsLaunched`, and sets `CT_LastOther` / `CT_LastOtherWarhead` to "". `CT_CitiesLost`, `CT_OrigCities` and the conflict state are not touched.
  - `CT_CheckWar()` calls it in the conflict-start branch, after `CT_ConflictNo++`.
  - `CT_CountLoss` and `CT_CountLaunch` are wrapped in `if (CT_InConflict==1)`. The EMP handler goes through `CT_CountLaunch`. In peace the counters hold the last war's totals.
  - No new globals and no new triggers. Cities and population still show whole-game values (step 5.3b).
  - Known: a loss in the up-to-a-minute between a ceasefire and the timer seeing it still counts (D23 amended).
  - **Review:** self-review plus 1 independent round, with no bugs. The names were checked by script against the faction file (180 match, none missing). Its fixes were applied and not re-reviewed (checklist and comments only): step 4 waits more than a minute after "at peace" (A30), a new step 5 checks that a war's first strike is counted, and 2 citation nits.
  - **Test asked for:** PHASE5_PLAN.md section 5, 5.3a (steps 1-5).

**Step 5.2 (conflict state) TESTED and PASSED (2026-12-19).** A30 and the reload question were settled in the 5.3a round.
- **5.2 test (new Conquest game as North America; 7 active factions, 3 inactive). Read from world.txt with a throwaway script:**
  - **Saves:** SAVE1 (Time 0), SAVE2 (35713), AUTO1 (36013), SAVE3 (53097), AUTO2 (72017), SAVE4 (89220), SAVE5 (91715), DATA (94167). The developer reports that loading the saves works.
  - **Step 0 PASS:** the 3 inactive factions save `FOR BOTH` / `EXECUTE "CT_FactionStart" ` / blank, the D27 shape, and the saves load.
  - **War 1 (NA vs Central America), step 1 PASS:** both factions have `CT_ConflictStart` 36666. That is not a minute tick (36001, 39601), so `War_Started FOR ME` started the conflict at once, on both sides. No other faction's state changed.
  - **Popup:** "war 1, 3 min" (screenshot at 14:44; popup from about 14:01, (50401-36666)/3600 = 3). PASS.
  - **Ceasefire, step 2 PASS:** SAVE3 (53097) has relations already neutral, a CeaseFire expiry of 89097 (= 53097 + 36000), and `CT_InConflict` still 1. The conflict ended at `CT_ConflictEnd` 54001, the next minute tick, in both factions (about 15 s later; D23 amended works as designed).
  - **War 2 (NA vs Europe), step 3 PASS:** NA `CT_ConflictNo` 2 and `CT_ConflictStart` 89221, again not a minute tick, so War_Started fired. Europe's first conflict started at 89221. The popup showed "war 2, 1 min". There was more than a minute of peace (54001 to 89221), so A30 was not exercised.
  - **Not confirmed:** whether play after a reload reached war 2. SAVE4 (89220) is one tick before it. If the developer loaded a save and then declared war on Europe, the War_Started trigger survived a reload.
  - **Side observation:** Central America and South America have a CeaseFire entry of 144193 = 54193 + 90000 (PeaceTreatyTimeout): an AI peace treaty, not a war. Neither one's conflict state moved, which is correct.
- **Step 5.2 (BUILT, REVIEWED and COMMITTED in d0dad09, 2026-12-18):**
- **PHASE5_PLAN.md updated first** for the D23 amendment and the P12 results: no Ceasefire trigger (start by `War_Started FOR ME`, end by the minute timer); A22 true, so the ceasefire mask (`CT_CeaseMask`) is dropped; Q8 decided and P12's result noted; A23 and Q11 still open (no surrender seen).
- **Step 5.2:**
  - **P12 removed:** `Maps/Events/CasualtyTracker_P12.txt` deleted; its USE line, its 22 `CT_P12*` globals and `CT_P12Start()` are gone. FOR BOTH holds the single `CT_FactionStart()` call again (D27). The 10 faction files are byte-identical (md5 c42b17f0...) and CRLF.
  - **New saved ints** (faction files): `CT_InConflict`, `CT_ConflictNo`, `CT_ConflictStart`, `CT_ConflictEnd`.
  - **`Maps/Events/CasualtyTracker.txt`:**
    - `BLOCK int CT_AtWarWith(int i)`: i != SelfID, `ENEMIES(SelfID, i)`, `FACTION_ACTIVE(i)`, `SURRENDERED(i)==0`, `SURRENDERED(SelfID)==0` (nested IFs). The `SURRENDERED(i)` check stays because A23 is untested.
    - `CT_CheckWar()`: counts IDs 0-9; starts a conflict (InConflict 1, ConflictNo++, ConflictStart = CURRENT_TICK, ConflictEnd 0) or ends it (InConflict 0, ConflictEnd = CURRENT_TICK). Changes nothing while the state is unchanged.
    - `CT_WarSetup()`: one `CT_CheckWar()` at game start, then `on each War_Started FOR ME CT_CheckWar()`. Called last in `CT_FactionStart()`, after `CT_CitySetup()`.
    - `CT_Heartbeat` calls `CT_CheckWar()` first (every faction), then the city recount, then the popup.
    - The popup starts with "war N, M min; " (whole minutes since the start) or "at peace; ". No reset or gate (5.3a).
  - **[ASSUMPTION A30] Known limit (review round 1):** a ceasefire followed by a new war within the same minute merges into the old conflict, because the end is seen only by the minute timer. A real fix needs saved per-enemy state, so it would be a new **[DECISION]**: raise it with the developer together with the 5.2 results. Test step 3 waits more than a minute after "at peace".
  - **Review:** self-review, then 2 independent rounds. Round 1: no bugs; the A30 edge case, plus 2 citation nits (applied). Round 2: nothing material; 3 plan-text nits (D23 table cell, ENEMIES form, a reload expectation in test step 2) applied, not re-reviewed (docs only).
  - **Test asked for:** PHASE5_PLAN.md section 5, 5.2 (steps 0-3; step 0 reloads a save from a game with inactive factions).

**Step 5.1 (probe P12) TESTED and DONE (2026-12-18). D27 (single-section layout) PASSED.** The Phase 5 plan (`PHASE5_PLAN.md`) was approved as written on 2026-12-18: D20 (revisited), D23-D26 and Q8-Q10 are in CLAUDE.md. It went through 3 independent plan reviews; round 3's fixes were not re-reviewed (cap).
- **Step 5.1 (P12, TEMPORARY):**
  - New file `Maps/Events/CasualtyTracker_P12.txt`. Its header is the reading guide: digit masks, expected values and citations.
  - All 10 faction files gain 22 TEMPORARY `CT_P12*` ints, a USE line after CasualtyTracker.txt, and `CT_P12Setup()` last in FOR BOTH. The files stay byte-identical and CRLF.
  - **Event counters:** War_Started FOR ME, Ceasefire FOR ME and Surrendered ME (one-shot, the shipped form). Each records its count, the tick of the last, and the enemy digit mask read inside the handler. A Game_Finished flag is set once.
  - **Every minute:** the minute counter, the tick, the enemy count three ways (two-argument ENEMIES, GET_RELATIONS==0, SIZE_OF(GET_ENEMIES)), the enemy digit mask, the relation digits (RelLo/RelHi), the one-argument ENEMIES bitscale, SURRENDERED(SelfID), and the SURRENDERED and FACTION_ACTIVE digit masks.
  - **Docs-only forms (A21):** War_Started FOR ME, Ceasefire FOR ME, GET_RELATIONS, SURRENDERED, FACTION_ACTIVE and one-argument ENEMIES. If one doesn't parse, the map won't load.
  - **Review:** self-review plus 2 independent rounds.
    - Round 1: no load-stoppers. The power-of-ten multiplier no longer overflows on the last loop pass, and the expected Minutes and ActiveAll values were corrected.
    - Round 2: nothing material. Applied, not re-reviewed: `on Surrendered ME` without `each` (now the exact shipped form), 2 citations, notes on inactive factions' digits, and FACTION_ACTIVE clearing on surrender. The plan's 5.1 checklist also got a ceasefire-length note.
  - **Test asked for:** PHASE5_PLAN.md section 5, 5.1.
- **P12 test (new Conquest game as North America; 3 active factions: NA 0, CA 1, SA 2; 7 inactive). Read from world.txt with a throwaway script:**
  - **Saves:**
    - SAVE1 "ready" (Time 0: scripts not yet run, everything 0)
    - SAVE2 "declared double war" (Time about 36001-36160)
    - AUTO3 (30:00) and AUTO1 (40:00)
    - SAVE3 "deal with central america" and SAVE4 "deal with south america" (both sampled at tick 169201)
    - AUTO2 (50:00)
    - SAVE5 "both ceasefires run out" (Time 207904) and DATA (the same)
  - **A21, every remaining docs-only form loads and works:**
    - GET_RELATIONS, SURRENDERED, FACTION_ACTIVE, one-argument ENEMIES and `War_Started FOR ME`.
    - The save rebuilds the last one as `ON EACH WAR_STARTED BETWEEN "North America" AND ANYONE`.
    - (`Ceasefire FOR ME` failed earlier; see below.)
  - **War_Started fires once per war, for both sides:**
    - NA WarEv 2 (it declared on CA and SA), CA 1, SA 1. All at tick 36160.
    - Inside the handler the relations had ALREADY changed: NA WarMask 110, CA and SA 1. So D23's event path works for starts.
    - SAVE2's Relations rows already show war (0) while WarEv is still 0. The declaration changes the relation, and the event follows a moment later.
  - **The three readings agree** (EnCount = RelCount = SetSize):
    - NA 2, CA 1, SA 1.
    - Bitscale NA 6 (bits 1 and 2), CA 1, SA 1. EnMask NA 110.
    - ActiveAll 111 (3 factions). All match the save rows.
  - **GET_RELATIONS uses the save's coding:** RelLo CA 22321 means NA war (0), self 1, SA allies (2). That's the Relations row `0 1 2`.
  - **A22 TRUE, a ceasefire reads as "not at war":**
    - After both deals, AUTO2 (tick 180001) has EnCount, RelCount and SetSize 0 and Bitscale 0 for all 3 factions, with RelLo 22222.
    - The save's Relations row is 1 (neutral). The `CeaseFire` row holds each ceasefire's **expiry tick**: NA-CA 207240, NA-SA 207644, about 36000 ticks (10 minutes) after the deals.
    - **The ceasefire-mask fallback is not needed.**
  - **Q8, an expired ceasefire does NOT bring the war back:**
    - SAVE5 (Time 207904, after both expiry ticks): Relations still 1 (neutral), no new War_Started (NA WarEv still 2).
    - The CeaseFire row keeps the old ticks.
    - Caveat: SAVE5 is only 260-664 ticks (4-11 s) after expiry. A war resumes only by a new declaration, which fires War_Started.
  - **Side observation:** CA and SA were allied (2) through AUTO1. By SAVE4 they were neutral (1), with a CeaseFire entry between them (261680).
  - **D27 save shape as predicted:** every inactive faction saves `FOR PLAYER` / `FOR BOTH` / `EXECUTE "CT_P12Start" ` / blank / `END` (SAVE5:3952-3956). **The developer loaded such a save with no error (2026-12-18): D27 PASS.**
  - **Not exercised:** a surrender (A23, Q11, SurrEv, A20) and Game_Finished.
- **P12 load failure (2026-12-18), fixed:** "(Maps/Events/CasualtyTracker_P12.txt, 193) variable Ceasefire not defined", in a 3-faction and a 10-faction game.
  - `on each Ceasefire FOR ME` doesn't load, although CEASEFIRE is in ICBM.exe's event keyword table. The War_Started line above it apparently parsed.
  - The trigger and its handler were removed. Its 3 `CT_P12Cease*` globals stay declared, unused (always 0).
  - A ceasefire is now seen only by the minute sample.
  - Review: 1 independent round. No load issues. Its 3 comment nits were applied, not re-reviewed.
  - **To raise after the P12 results:** a D23 amendment (no Ceasefire trigger: a war's end is detected by the timer only, up to a minute late), and the A22 fallback can't use that trigger. See PHASE5_PLAN.md section 7.
- **BUG FOUND (2026-12-18, while starting the P12 test): saves with inactive factions don't load.**
  - The game showed "Map loading error: (SAVES/DATA/world.txt, 2294) variable BOTH not defined". DATA is the 4.3 test's exit autosave (20:20): the Phase 4 build, no P12, 8 inactive factions.
  - **Cause:**
    - An inactive faction never runs its script, so the save keeps the script as written. Line 2293 holds `EXECUTE "SetCommonAIEvents" ` from FOR AI, with no "triggered" mark.
    - The next line is our non-empty `FOR BOTH`. The loader reads the two as `EXECUTE ... FOR BOTH`: the same family as the earlier "variable PLAYER not defined" bug.
    - Vanilla is safe because its FOR BOTH is empty, so the saver omits it. In vanilla SAVE9 (:2955-2957), the unexecuted EXECUTE is followed by END.
    - Active factions are safe: their FOR AI line is marked "triggered".
  - **Scope:** this is in every build since Phase 1, and in P12. It only bites when **loading** a save from a game with inactive factions. Full 10-faction games were unaffected (every earlier reload test). Reading the values from world.txt still works.
  - **[DECISION D27] APPROVED (developer, 2026-12-18) and BUILT (582bcf9), awaiting the in-game reload test:**
    - Proposal: one section only. FOR BOTH holds a single `CT_FactionStart()` call, which calls `SetCommonAIEvents()` when `SelfID!=PlayerID`, then our setups. FOR AI is removed.
    - [ASSUMPTION A29] In single player, the AI factions are the active factions other than PlayerID. Ch17: PlayerID is -1 if there is none, so then every faction gets the AI events, as FOR AI did. Its value at game start is unverified, but `SetCommonAIEvents()` is empty in every base mode, so a wrong value shows no symptom.
    - **Review:** self-review plus 1 independent round. No bugs. It confirmed from the save format that an inactive faction will now save `FOR PLAYER` / `FOR BOTH` / `EXECUTE "CT_P12Start" ` / `END`, the vanilla shape. Its 2 doc fixes and 3 comment nits were applied, not re-reviewed (docs and comments only).
    - **Test:** a new game with some factions inactive. Save, then load that save (step 0 of the 5.1 checklist in PHASE5_PLAN.md).

**Phase 4 SIGNED OFF by the developer (2026-12-18). Steps 4.1 (probe P11), 4.2 (population lost) and 4.3 (cities lost) are built, reviewed, tested and committed; 4.4 is skipped (D20 = A). No Phase 5 work has started. Step 4.2 (population lost) PASSED and was committed in c446555. Step 4.1 (probe P11) was tested and committed in a1e60ca.** Phase 3 was signed off on 2026-12-18. The Phase 4 plan (`PHASE4_PLAN.md`) was approved as written, with D18-D22 and Q7 (CLAUDE.md).
- **4.3 test (new Conquest game, NA vs Central America only: the other 8 factions were inactive, `Active false`):**
  - **Saves:** SAVE1 "start", AUTO1 (10:00), SAVE2 "whitehorse destroyed", SAVE3 "yellowknife destroyed", AUTO2 (20:00), SAVE4 "ciudad captured", DATA.
  - **Inactive factions run no script at all.** In their blocks the whole FOR BOTH (and SetCommonAIEvents) stays unexecuted all game, so their `CT_` values stay 0. That is expected game behaviour, not a bug: they have no units and fight no war.
  - **Start count:** NA and CA have `CT_OrigCities` 52 from SAVE1 on, and `CT_CitiesLost` 0.
  - **Two cities lost:**
    - Whitehorse (28,201) and Yellowknife (20,344), both in the Canadian Arctic, went to 0.
    - NA's `CT_CitiesLost` stayed 0 at SAVE2 and SAVE3, saved within the same minute; the recount runs once a minute (D22). It was **2** at AUTO2 and after.
    - The popup (screenshot, about 21:01) shows "cities 2", and "population lost 48545" = 28,201 + 20,344 exactly.
    - 2, not 4: no double count, whether the region was removed or not. The save doesn't show which way they were counted.
  - **Capture (D7) PASS:** NA captured Ciudad Juarez (CA, still 2,142,545 of 2,143,539). Both factions' `CT_CitiesLost` stayed the same (NA 2, CA 0).
  - **Not exercised:**
    - A20: a surrender or annexation (needs a war long enough for one).
    - A city under 10% whose region is still standing. The same form counted Honolulu at 4% in P11.
    - Captured-then-destroyed (Q7), which is hard to stage.
- **Step 4.3:**
  - **Faction files** (all 10 identical, CRLF):
    - new saved int `CT_OrigCities` (D21)
    - the `CT_CitiesLost` comment now says it is recounted
    - `CT_CitySetup()` is called last in FOR BOTH
  - **`Maps/Events/CasualtyTracker.txt`:**
    - `int CT_CountOrigCities()`: the P11 forms. `Select CITIES POPULATION>=0`, then `REGION_ORIGINAL_OWNER(REGION_ID(C))==SelfID`.
    - `CT_RecountCities()`: one pass. It sets `CT_CitiesLost` = (original cities found with `POPULATION_PERCENT<10`) + max(0, `CT_OrigCities` - found).
    - `CT_CitySetup()`: sets `CT_OrigCities` once at game start.
    - `CT_Heartbeat` calls `CT_RecountCities()` before the player gate, so every faction is recounted every minute (D22).
    - The dead VirtualCity branch in `CT_CountLoss` is left as is; the recount overwrites it.
  - **[ASSUMPTION A20]:** REGION_ORIGINAL_OWNER never changes during a game. If a surrender or annexation rewrote it, the old owner would count a capture as removed cities. The 4.3 test checks it.
  - **Old saves:** a save from before 4.3 has `CT_OrigCities` 0, so only the under-10% part counts there. Tests use new games.
  - **Review:** self-review plus 1 independent round, with no bugs. Its should-fix (A20) became a test step and a comment. Its 3 comment nits (the Honolulu wording and 2 citations) were applied and not re-reviewed (comments only).
  - **Test asked for:** a new Conquest game as North America. Expect the popup's "cities N".
    1. Save at the start: `CT_OrigCities` 52 in every faction, `CT_CitiesLost` 0.
    2. Push one of your cities under 10%: cities goes to 1.
    3. Destroy a whole region: its cities count, and nothing is double-counted.
    4. Capture an enemy city: no change for either side.
    5. If a faction surrenders or loses many cities to capture (A20): save. Its `CT_CitiesLost` must not jump without destruction.
    6. Save after each step.
- **4.2 test (new Conquest game as North America):**
  - **Saves:** SAVE1 "ready", AUTO2 (20:00), AUTO3 (30:00), AUTO1 (40:00), SAVE2 "texas lost", SAVE3 "texas nuked + some other nukes", DATA (exit autosave).
  - **Popup** (screenshot, game time about 47:49): "...; population lost 47768413; warheads launched 14, other warheads 0, 50M nuke_heavy 14". It loads, renders, and sits in the right place.
  - **Exact check against world.txt (SAVE3):**
    - NA's original cities with losses come to 48,695,425 in all. That includes the 4 Texas cities captured by Central America (OriginalOwner 0) and then nuked: San Antonio, Oklahoma City, Dallas and Houston, 11,474,026 together.
    - Leave out the 4 West Coast cities hit around the screenshot (Los Angeles 792,483, San Francisco 47,152, Seattle 52,645, Phoenix 34,732; 927,012 together) and the rest is **47,768,413, exactly the popup value**. The popup samples once a minute, so it most likely predates those hits (the "Los Angeles hit" log line shows behind it). Inferred, not confirmed by the developer.
  - **Sub-case 6 PASS:** deaths in captured Texas still count for NA, the original owner. Without them the popup could be at most 36,294,387.
  - **Not reported:** the comparison with the game's own population figure (checklist step 3). The save check is exact, so it covers it.
- **Step 4.2:**
  - **P11 removed:** its file was deleted, and the 10 faction files are byte-identical to db65484 again (CRLF; `git diff db65484 -- Maps/EarthRRUltraV3.virtual` is empty).
  - **`Maps/Events/CasualtyTracker.txt`:**
    - Adds `BLOCK int CT_PopulationLost(int ID)`, the shipped GetFactionTrueCasualties formula (Scenario/LIB/Common.txt:5-7). It takes a faction ID so a later display can read enemies too.
    - `CT_ShowLosses` appends "; population lost N" in raw people (D18), between the losses and "; warheads launched".
    - No new globals and no new triggers, so nothing new is saved.
  - **Review:** self-review plus 1 independent round, with no bugs. Its 2 comment nits (the D7 evidence wording and a citation for a def after statements, Main-1/EVENTS/China.txt:10) were applied and not re-reviewed (comments only).
  - **Test asked for** (PHASE4_PLAN.md section 5, 4.2): a new Conquest game as North America.
    1. Note the population figure.
    2. Strike your own territory before any capture, then pause.
    3. The popup's "population lost" should equal the drop in the game's figure, read at the same moment.
    4. Save, so the exact value can be checked against world.txt.
- **P11 test (new Conquest game as North America; read from world.txt; zero-valued ints are not written to saves, so a missing line = 0):**
  - **Saves:**
    - AUTO1 (9:59)
    - SAVE1 "pre strike"
    - SAVE2 "alaska destroyed"
    - AUTO2 (20:00)
    - SAVE3 "war declared"
    - SAVE4 "hawaii destroyed"
    - SAVE5 "canadian arctic destroyed"
    - AUTO3 (30:00) and DATA (exit autosave)
  - **Everything loads and runs:** every docs-only form parsed. The saved triggers read `ON EACH TIME 36001 EXECUTE "CT_P11Sample"`, `REGION_DESTROYED ANYTHING OF "<own faction>"` (ME is resolved to the faction name), and both `CASUALTIES ANYTHING KILLED -> (N) [ATTACKER "North America"]` lines.
  - **D21 A works (A19 confirmed):** every faction has StartCities = Cities = CitiesSel = 52, and AllCities = 520 at the start. The in-SELECT form agreed with the ForEach form in every sample.
  - **A18 holds:** InitOrigPop stayed constant in all 10 factions throughout, including after region removals.
  - **Population lives only in cities:** OrigPopSum = InitOrigPop, and PopSum = OrigPop, everywhere until a region was removed.
  - **Population lost = the STAT difference, exactly:**
    - For all 10 factions, Killed (the sum of Casualties KILLED) = InitOrigPop - OrigPop, to the person. NA had 1,192,122 at AUTO3.
    - NA's sum of (original - current) over its 4 struck cities in world.txt (Anchorage 298,192, Honolulu 853,252 to 7,867, Whitehorse 28,201, Yellowknife 20,344) is also exactly 1,192,122.
    - Russia lost 6 original cities to Europe (Captured 6, its POPULATION fell, Europe's rose), but its ORIGINAL_POPULATION ignored the captures. Its Killed still equals its STAT difference.
  - **REGIONS ARE REMOVED (this corrects PHASE4_PLAN section 2):**
    - AllCities went 520, 519 (Alaska), 518, then 516 (Hawaii, Canadian Arctic). NA's Cities went 52, 51, 50, then 48.
    - RegDestroyed = 3, one per region: `Region_Destroyed ANY OF ME` fires for the owner.
    - world.txt keeps every city line even after its region is removed (Anchorage `298192;Anchorage;0`). That is why the old saves showed 520 cities: the old evidence was wrong. SELECT skips the removed ones.
  - **Removal is not zero population:**
    - Hawaii was removed with Honolulu at 7,867 (0.9%).
    - Those survivors stay in ORIGINAL_POPULATION but leave POPULATION. NA's OrigPop - Pop = 7,867 at SAVE5, with no captures.
    - They are not counted as killed, which is consistent with "population lost = STAT difference".
  - **Cities do reach 0:** Anchorage, Whitehorse and Yellowknife ended at 0. At SAVE2 the sample caught Anchorage at 0 (Below1 1, LowPct 0) just before its region was removed.
    - Below* drop back to 0 once the region is gone, because SELECT skips it. So D19 A needs the removed-region term: StartCities - Cities = 4 at AUTO3, the right answer, while Below10 alone gives 0.
  - **ATTACKER filter works (D20):**
    - NA: KilledBy = Killed (only its own strikes hit it).
    - The 6 other factions with Killed > 0 (CA, SA, EU, RU, ME, SS) have KilledBy = 0. They were hit by others, so the filter narrows. An ignored filter would have given KilledBy = Killed everywhere.
    - Casualties fires and its KILLED value is exact.
  - **Not exercised:**
    - No save was named as a reload (step 4). Samples ran 30 at SAVE5, then 31 at AUTO3 and DATA. Timer survival across a reload was already shown by P7 and Phase 3.
    - Whether Casualties goes to the current or the original owner for a captured city: Russia's numbers are consistent either way.
- **Step 4.1 (P11):**
  - New file `Maps/Events/CasualtyTracker_P11.txt`, with blocks `CT_P11CountOrig`, `CT_P11Sample`, `CT_P11RegionGone`, `CT_P11Kill`, `CT_P11KillBy` and `CT_P11Setup`. The reading guide, expected values and citations are in its header.
  - All 10 faction files get 19 TEMPORARY `CT_P11*` int globals, a USE line after CasualtyTracker.txt, and `CT_P11Setup()` last in FOR BOTH. The files are byte-identical and stay CRLF.
  - **Setup (game start):** sets `CT_P11StartCities` once, takes one sample, then registers four triggers:
    - a 1-minute sample timer
    - `Region_Destroyed ANY OF ME`
    - `Casualties anything KILLED ->(int N)`
    - the same with `ATTACKER "North America"`
  - **Sample (every minute):** all values are recomputed. It records:
    - the 3 STATs
    - the original-city count (D21 A: `Select CITIES POPULATION>=0`, then a ForEach with `REGION_ORIGINAL_OWNER(REGION_ID(C))==SelfID`)
    - the in-SELECT cross-check count
    - the all-owners total
    - the counts below 50/25/10/1% and LowPct
    - OrigPopSum, PopSum and Captured
    Only Samples and the event counters accumulate. Casualties only adds positive KILLED values (a missing embedded int reads -1, ch15).
  - **Deviations from the 4.1 row:**
    - 2 extra globals: `CT_P11Samples` (did the timer survive a reload?) and `CT_P11PopSum` (POPULATION(unit) against the ORIGINAL_POPULATION STAT).
    - 19 globals instead of "about 15".
    - Region_Destroyed is built with `OF ME`, the shipped form (Main-2/EVENTS/Soviet Union.txt:106), not `OF SelfID`. The plan row now notes this.
  - **ATTACKER faction:** "North America", the same in all files (Maps/EarthRRUltra.txt:181). The developer plays NA.
  - **Docs-only forms** (any one could stop the file loading):
    - the always-true SELECT and the in-SELECT `REGION_ORIGINAL_OWNER(REGION_ID)`
    - POPULATION/ORIGINAL_POPULATION/POPULATION_PERCENT on a unit
    - Region_Destroyed ANY OF
    - Casualties KILLED ->(int) [ATTACKER]
  - **Review:** self-review, then 2 independent rounds.
    - Round 1: no bugs. Applied: `OF SelfID` changed to the shipped `OF ME`, a N>0 guard in the Casualties handlers, clearer expected values, and an ATTACKER reading note (play as NA).
    - Round 2: no bugs. Its 6 comment and reading-guide nits were applied and not re-reviewed (comments only): inconclusive-ATTACKER guidance, the ME/plan note, the ++ local citation, the "only Samples accumulates" wording, OrigPopSum after a region removal, and LowPct 99 on a fresh game.
  - **Test asked for** (PHASE4_PLAN.md section 5, 4.1): a new Conquest game as North America.
    1. Save at the start.
    2. Nuke one of your own cities hard, then save.
    3. If possible, destroy a whole region, then save.
    4. Reload, wait a minute, then save.
    Optionally, strike one enemy city as NA, for the ATTACKER check.
- **3.3 test (new Conquest game; player = North America):**
  - SAVE1 "ready": player 0. Sub-Saharan Africa (AI) had already launched `6x500kt_MRBM` 2 times (total 2): AI launches count by type.
  - SAVE2 "n asat fired": `Nuclear_ASAT` 1, total 1 (counted once, so D17 holds).
  - SAVE3 "cobalt fired": `ICBM_10M_Cobalt` 1, total 2.
  - SAVE4 "mirv fired": `6x1M_ICBM` 1, total 3.
  - SAVE5 "mirv separated": unchanged (a MIRV counts once).
  - SAVE6 "rabbit fever fired": unchanged, Other 0. A biological weapon (Rabbit Fever, Biological explosion: Damage 0.25, PollutionSize 0, explosion.txt:2009) fired neither trigger, which supports **A12**. No chemical weapon was fired; it has the same Damage > 0 / PollutionSize 0 structure.
  - SAVE7 "save reload", then SAVE8 "mirv fired": `6x1M_ICBM` 2, total 4. **Counting continues after a reload.**
  - Every save: per-type counters + Other = total, and `CT_W_Other` = 0 everywhere.
  - Popup (screenshot): "...warheads launched 4, other warheads 0, Nuclear ASAT 1, ICBM (10M Cobalt) 1, 6x1M ICBM 2".
  - Not exercised this round: a per-type EMP counter. The EMP total was confirmed in 3.2, and the type dispatch is the same code path.
- **Step 3.3:**
  - Each faction file declares 107 `CT_W_<name>` ints, `CT_W_Other` and the TEMPORARY `CT_LastOtherWarhead`.
  - `CasualtyTracker.txt` adds `int CT_CountWarheadType(string M)`, a generated dispatch in the CT_CountUnit pattern. `CT_CountLaunch` adds 1 to the total, then either one type counter or Other (keeping the last Other name).
  - The popup adds, after the losses: "; warheads launched N, other warheads N, <type> n, ...", listing only types with launches.
  - **List:** every [MISSILE] with a Nuclear- or EMP-type explosion by the ch03 rule (top-level properties): 107 types, 100 nuclear and 7 EMP-only. Left out: definitions in `/* */` blocks (the heavy torpedoes) and the 7 MIRV warheads (any missile named after `Heads N`, including "1M warhead fusion").
  - **[ASSUMPTION A12]:** `PollutionSize 0` counts as no pollution. Without that reading, the 30 chemical and biological weapons would count as Nuclear. The test fires one chemical weapon to check.
  - The throwaway generator is not in the repo, the same as Phase 2's.
  - **Review:** self-review plus 2 independent rounds.
    - Round 1 found no functional bugs. It found that the generator kept the 2 commented-out heavy torpedoes and "1M warhead fusion" (a 7th MIRV warhead), and that A12 was unlabeled. The generator was fixed (block comments stripped, MIRV warheads taken from `Heads`) and everything regenerated.
    - Round 2 found no bugs, re-derived the same 107 names independently and checked the sum invariant (types + Other = total). Its 3 nits were applied and not re-reviewed: the Other-name length comment, the label "other warheads", and plan wording.
  - Test asked for: a new Conquest game; one EMP weapon, one Nuclear ASAT, one MIRV, one chemical weapon (A12), saving after each, plus one reload.
- **3.2 test (new Conquest game; player = North America; all AI factions 0):**
  - SAVE1 "ready": 0.
  - SAVE2 "emp launched": **1**. A plain EMP weapon counted through `Launched EMP`; this is the first time one has been seen in-game. The total doesn't record which EMP weapon it was.
  - SAVE3 "launched n asat": **2**. The ASAT added 1, not 2, so D17's skip works.
  - SAVE4 "launched icbm": **3**.
  - DATA (exit autosave): 3.
  - The popup showed "...other 0; warheads launched 2" (screenshot, between SAVE3 and SAVE4).
  - Every save stores both triggers in all 10 factions: `ON EACH LAUNCHED ANY {NUKE} -> (M) EXECUTE "CT_CountLaunch"` and `ANY {EMP} ... "CT_CountEmpLaunch"`. No CT_P10 leftovers.
  - Not checked this round: reloading a save and seeing the count keep rising (P7 showed FOR BOTH triggers survive a reload). P10 is REMOVED. Decided (developer, 2026-12-18): D14 = one counter per missile type (step 3.3); D16 = two triggers, NUKE + EMP; D17 = the EMP handler skips missiles that also have a nuclear explosion (base game: Nuclear ASAT); Q4 = defensive nukes count; Q5 = EMP counts, chem/bio don't. Tests always use new games, with no save warnings. All recorded in CLAUDE.md and PHASE3_PLAN.md.
- **Step 3.2:**
  - P10 removed: its file is deleted and the faction files are restored to 4609dfc.
  - Each faction file adds `def int CT_WarheadsLaunched = 0` and calls `CT_LaunchSetup()` from FOR BOTH after `CT_LossSetup()`.
  - `Maps/Events/CasualtyTracker.txt` adds `CT_CountLaunch(string M)` (total++; M is kept for step 3.3), `CT_CountEmpLaunch(string M)` (skips "Nuclear ASAT", using string `!=` from Main-4/EVENTS/Soviet Union.txt:143) and `CT_LaunchSetup()`, which registers `on each Launched NUKE` and `on each Launched EMP`, both `->(string M)`.
  - The popup adds "; warheads launched N" (no `|`, per the Phase 1 review).
  - Review: self-review plus 1 independent round, with no bugs. The reviewer parsed every base missile by the ch03 rule: only Nuclear ASAT has both explosion types, and only the 7 EMP weapons are EMP-only, so there are no other double or false counts. Its 1 comment nit (other mods' missiles not covered by D17) was applied and not re-reviewed.
  - Test asked for: a new Conquest game; one plain EMP weapon, one Nuclear ASAT and one ordinary nuke, saving after each.
- **3.1b test (new Conquest game; saves named in version.num; player = North America = faction 0):**
  - SAVE1 "pre": all 0.
  - SAVE2 "launched cobalt": Launches 1, Name1 "ICBM (1M Cobalt)". This was a cobalt ICBM, not an EMP weapon.
  - SAVE3 "launched nuclear asat": **Launches 2, Emp 1**, Name1 "EMP Nuclear ASAT", Name2 "Nuclear ASAT". **One ASAT fired BOTH triggers, as predicted, so D16 double-counts it.** This also shows `Launched EMP` parses and fires (A11/ch03 supported).
  - AUTO2 (between): Launches 5, Emp 3. Consistent with 2 more ASATs (each +1/+1) plus 1 NUKE-only launch whose name was pushed out (inferred).
  - SAVE4 "launched nuclear sam": Launches 6, Emp 3, Name1 "Nuclear SAM". **A nuclear SAM comes through NUKE only**, as predicted.
  - DATA (exit autosave): Launches 7 (one more Nuclear SAM; SAM sites fire on their own, AutoEngage).
  - AI: Europe launched "6x1M ICBM" 3 times (Launches 3, Emp 0): AI launches count, and a MIRV counts once.
  - **Untested:** a pure EMP weapon (e.g. ICBM (1M EMP)) through `Launched EMP`. It is expected to work (same ch03 rule, and the trigger demonstrably fires), but it has not been seen.
- **Step 3.1b:** `CT_P10Setup()` also registers `on each Launched EMP ->(string M) CT_P10E(M)`. `CT_P10E` increments the new global `CT_P10Emp` (declared in all 10 faction files) and pushes "EMP " + the name into Name1-3. The reading guide is in the P10 header.
  - Review: self-review plus 2 independent rounds. Round 1 found no code bugs, but the test plan missed the Nuclear ASAT, which carries zero-damage EMP_Blast and Nuke_ASAT_EMP explosions next to Tac_Nuke_2, so it likely fires BOTH triggers. The guide and checklist were fixed. Round 2 found no bugs. Its 3 comment nits were applied and not re-reviewed (comments only): the ch03 citation, the note on 2 name slots, and the comment moved off the trigger line.
  - ch03 rule (via review, docs): an explosion with no Type line is Nuclear if it has damage and a PollutionSize, and EMP if its Damage is 0 (no MinCasualties). Only 8 missiles have an EMP-type explosion: Nuclear ASAT, plus 7 EMP weapons.
  - Test asked for: a new Conquest game; save after each of 1 EMP weapon, 1 Nuclear ASAT and 1 Nuclear SAM/ABM. Decided 2026-12-18 (developer): D16 = option A (two triggers, `Launched NUKE` + `Launched EMP`), Q4 = defensive nukes count, Q5 = EMP counts and chem/bio don't, D14 = one counter per missile type. Testing: every test uses a new game, with no save-incompatibility warnings (developer). All recorded in CLAUDE.md and PHASE3_PLAN.md.
- **A10 dropped, replaced by A11 (research 2026-12-18):** ch15 defines `NUKE` as "an explosion of the Nuclear type" and `EMP`, `SPECIAL`, `CHEM`, `BIO`, `MASS` as separate filters. `ICBM (1M EMP)` uses `nuke_1000_EMP` with `Damage 0.0` (Units/explosion.txt:1723); comments at explosion.txt:56,72 say zero-damage explosions count as EMP weapons. All 7 EMP weapons have Damage 0; cobalt, salted, HGVs and defensive nukes use ordinary nuclear explosions and should match NUKE. Ch16 also says warheads released by a missile don't throw Launched (agrees with A6 false). No shipped file uses `Launched EMP` or `ANY {...}`: docs only.
- **P10 test 3 (new Conquest game, 2026-12-18; SAVE1-5 named in version.num; only North America launched, every AI 0):**
  - SAVE1 "pre dropped cobalt": Launches 0. SAVE2 "post dropped cobalt": 1, Name1 "500kt Light Cobalt Bomb". SAVE3 "pre cobalt icbm": unchanged.
  - SAVE4 "post cobalt icbm": 2, Name1 "ICBM (10M Cobalt)".
  - SAVE5 "launched nuclear torpedo": **20**, Name1 "Nuclear Torpedo", Name2/3 "Nuclear Artillery".
  - **A10 FALSE, A11 supported:** cobalt weapons are `Class "UC_Spec_Weapon"` and counted. Nuclear Artillery has no Class (`Type "NukeArtillery"`, Missile_defs.txt:1502) and is counted. Nuclear Torpedo is `Type "Torpedo"` (:10419) and is counted. All use ordinary nuclear explosions; the only weapon missed so far is the zero-damage EMP ICBM.
  - **Nuclear Artillery fires on its own:** `Weapon "Nuclear Artillery" 20000 Launch 1 Time 150 AutoEngage` on Army_Division (Units.txt:5611) and Army_Base (:6297). The 18 launches between SAVE4 and SAVE5 are 1 torpedo plus, most likely, 17 artillery shells (only the last 3 names are kept, so this is inferred). Under Q4 they count; expect artillery to dominate the counts.
  - Still untested: a defensive nuclear interceptor (ABM/SAM), and EMP through `Launched EMP` (step 3.1b).

- **P10 (TEMPORARY, step 3.1, tested twice, still installed):** `Maps/Events/CasualtyTracker_P10.txt` holds `CT_P10(string M)` and `CT_P10Setup()`, which registers `on each Launched NUKE ->(string M) CT_P10(M)` (the P2 form). In all 10 faction files: ints `CT_P10Launches` (every Launched NUKE) and `CT_P10Heads` (name is one of the 6 MIRV warhead definitions, Missile_defs.txt:2701-3010), strings `CT_P10Name1/2/3` (last 3 names, newest first; at most 31 characters), a USE line after the existing two and `CT_P10Setup()` after `CT_LossSetup()` under FOR BOTH. Answers A6 (do warhead releases fire Launched?) and A7 (which names NUKE reports). Reading guide in the file header.
  - Review: self-review + 1 independent round: no bugs. Its 4 nits were comment fixes (max name length 31, some MIRVs carry 8 or 12 heads, a looser citation, save right after each launch); applied, not re-reviewed (comments only).
  - Saves: P10 saves won't load once P10 is removed (throwaway games). Phase 2 saves loaded with this build won't count launches (trigger registered at game start only).
  - Test asked for: new Conquest game; one plain nuke, save; one MIRV (3x/6x...), save; a defensive nuclear interceptor if possible, save; report the slots.
- **P10 test 2 (new game, 2026-12-18; saves named in version.num `NAME`, all other factions 0):**
  - SAVE1 "N ASAT ready": Launches 0. SAVE2 "N ASAT launched": NA Launches 1, Name1 "Nuclear ASAT". SAVE3 "N ASAT hit": unchanged.
  - SAVE4 "EMP launched", SAVE5 "3 EMP launched", SAVE6 "2 EMP hits": **unchanged (Launches 1)**. The EMP launches were not reported.
  - So NUKE does **not** go by `Type "Nuke"`: the Nuclear ASAT is `Type "AntiSat"` (Missile_defs.txt:1087) and counted. Every counted name so far has a `Class "UC_Nuke_Weapon"` or `"UC_Nuke_Tac_Weapon"`. The EMP missiles (e.g. `500kt_SLBM_EMP`, :11532) are `Type "Nuke"` with `Class "UC_Spec_Weapon"`.
  - **Hypothesis A10 (untested):** NUKE matches the UC_Nuke_* classes. Then UC_Spec_Weapon (20 Type "Nuke" entries: EMP, cobalt and salted) and the 14 Type "Nuke" entries with no Class (6 MIRV warheads, the HGVs) are NOT counted, while nuclear ABMs, torpedoes, depth charges and ALCM-N are (UC_Nuke_Tac_Weapon). Depends on which EMP weapon was fired (asked).
  - **EMP weapon (developer):** 1MT EMP ICBMs from 3 Missile Silos = `ICBM (1M EMP)` (Missile_defs.txt:5941: `Type "Nuke"`, `Class "UC_Spec_Weapon"`, GenevaCategory "EMP Weapons"; silo config "1M EMP ICBM", Units.txt:1040-1042). So a `Type "Nuke"` missile is NOT reported by `Launched NUKE`. **A10 is supported** (not proven for every class): reported = UC_Nuke_Weapon (3 names) and UC_Nuke_Tac_Weapon (Nuclear ASAT); not reported = UC_Spec_Weapon (EMP ICBM).
  - Untested: a cobalt or salted weapon (UC_Spec_Weapon), an HGV (Type "Nuke", no Class), nuclear ABM / torpedo / depth charge (UC_Nuke_Tac_Weapon, expected to count under A10).
  - **[DECISION D16] OPEN (developer):** how should step 3.2 catch the special nukes (EMP, cobalt, salted; Q5) and the class-less HGVs, given `Launched NUKE` skips them? Options to lay out next session, each backed by ch16 and game files, e.g. a second trigger with another filter (ch16 filter list to check: is there a `SPECIAL`-style keyword or a class/type filter?), or `Launched` with a broader filter and a name check in the block. Or accept NUKE as is and scope Phase 3 to what it reports. Q4 (defensive nukes) is tied to it: under A10 ABMs, torpedoes and depth charges ARE counted by NUKE.
- **P10 result (SAVE1-5, one Conquest game, 2026-12-18; read from world.txt):**
  - The trigger saved as `ON EACH LAUNCHED ANY {NUKE} -> (M) EXECUTE "CT_P10"` in all 10 factions. The popup still shows (screenshot).
  - SAVE1, SAVE2 (player used conventional ASATs, developer-confirmed): Launches 0 in every faction. Conventional ASATs don't match NUKE (expected: not nuclear).
  - SAVE3 (plain nuke): NA Launches 1, Name1 "ICBM (500kt Heavy)".
  - SAVE4 (MIRV launched): NA Launches 2, Name1 "6x1M ICBM". The carrier's name is reported.
  - SAVE5 (after the MIRV separated): unchanged, Launches 2 and Heads 0. **A6 FALSE: releasing warheads doesn't fire Launched**, so D13 holds with no filter (one MIRV = 1).
  - No AI faction launched a nuke in SAVE1-5 (all others 0).
  - **A7 partial:** offensive ICBMs (single and MIRV) match. Still untested: the `Nuclear ASAT` (Missile_defs.txt:1087, Type "AntiSat", Class "UC_Nuke_Tac_Weapon"), defensive nuclear interceptors, nuclear torpedoes and EMP. Whether NUKE goes by Type or Class is unknown.

Phase 2 summary. All planned steps are done and tested in Conquest and Standoff:
- 2.1: Phase 1 probes removed.
- 2.2: probe P8 run and removed.
- 2.3: per-type loss counters for units and buildings, plus the test display.
- P9 (D12): run and removed (`git diff` against bbae5b4 on Maps/ is empty).

Plan: `PHASE2_PLAN.md`; decisions D8-D12 are in CLAUDE.md. No step 2.4 is needed: captures don't fire Destroyed, and the developer confirmed Central-South Asia's jump between the P9 saves was destruction, not a capture. Cities never fire Destroyed; their count moves to Phase 4 (D11).

Carry-overs for later phases:
- Counts cover the whole game, including peacetime losses. Scoping them to a war is Phase 5.
- The display is the temporary one-line popup. The real display is Phase 6.
- `CT_CitiesLost` and the TEMPORARY `CT_LastOther` stay declared, for save compatibility.
- Saves from the P9 build no longer load.

- **2.3 test 1 (SAVE1 Conquest, SAVE2 = 2 minutes later; both load, with long message on screen):**
  - Counting PASS: North America's per-type counters sum exactly to its totals (units 117, buildings 3). All 10 starting armies counted: Army_Division 8 at SAVE1 and 10 at SAVE2 (the last 2 died between saves; Air_Transport stayed 6). All 10 factions count; CT_L_Other = 0 and CT_CitiesLost = 0 everywhere (no missiles or unknown types fall through).
  - Display BUG (fixed, not yet retested): the totals showed blank ("units , buildings , ..."). Ints inside a `def string Txt = "..." + int` initializer render empty; `Txt = Txt + "..." + int` renders fine. Fix: `Txt = ""`, then one append per total. Fresh independent review: no bugs; the one-append-per-int form was its suggestion.
- **2.3 test 2 (SAVE1 Conquest, loads; a Standoff game also loads and shows the popup):**
  - Display fix PASS: the totals show numbers ("units 10, buildings 0, cities 0, other 0, ...").
  - **A1 PASS (Destroyed INACTIVE):** North America lost a full carrier (Units.txt: Attack 30, EW_Aircraft 6, Naval AWACS 2, Navy_Helicopter 4 = 42 aircraft). The save counts exactly Attack 30, EW_Aircraft 6, Naval_AWACS 2, Navy_Helicopter 4, Carrier 1: every plane, whether shot down, airborne or on board, counted once. An army inside a transport that crashed counted too (Army_Division 3 = 2 destroyed + 1 aboard; Air_Transport 1).
  - The developer's impression that the carrier was under-counted came from a popup taken before the carrier and the transport were lost (units 10 at 12:54; units 49 in the save).
  - Non-war losses (the transport that ran out of range) count. Scoping counts to a war is Phase 5.
  - Still to test: a city wiped out (A3), and a capture without destruction (D7, step 2.4 if it counts).
- **2.3 test 3 (SAVE1 Conquest: one of the player's regions completely destroyed, two regions captured):**
  - **A3 FALSE:** CT_CitiesLost = 0 and CT_L_Other = 0, so a wiped-out city does not fire Destroyed. The city category needs another source: **[DECISION D11] pending.**
  - **Captures: inconclusive.** The player's totals are units 91, buildings 29 (Missile_Silo 11, Fixed_LW_radar 8, Security_Checkpoint 5, Army_Base 3, Airport 1, Tactical_Airbase 1). The save can't show which of these were destroyed and which were taken in the captured regions. Unit records aren't in world.txt; it lists cities with `OriginalOwner 0` after Dallas and Houston, which points to captured cities. D12 (developer): probe first.
- **P9 (TEMPORARY):** `Maps/Events/CasualtyTracker_P9.txt` plus, in all 10 faction files, the globals CT_P9Seen/Alive/NotMine and CT_P9LastOdd, a USE line and a `CT_P9Setup()` call. It listens to plain and INACTIVE Destroyed and counts events whose unit has HEALTH>0 or an OWNER other than SelfID. The reading guide is in the file header: a control kill first, then saves A and B around a capture, compared for both the old owner and the capturer. Review: 2 independent rounds, no code bugs. Round 1 added the INACTIVE trigger and the before/after reading. Round 2 added the Seen-vs-visible-kills check and the capturer side; that last comment-only change was not re-reviewed.
- If captures fire Destroyed: step 2.4 (filter), with its method as a new [DECISION].
- **P9 result (SAVE1 = A before a capture of a player region, SAVE2 = B after; new Conquest game):**
  - Control PASS: across all 10 factions, 384 Destroyed events and CT_P9Alive = CT_P9NotMine = 0 in both saves. HEALTH and OWNER give dead-unit answers on real kills, and nothing counted was alive or re-owned.
  - Consistency: in every faction, CT_P9Seen == CT_UnitsLost + CT_BuildingsLost (each event counted once, nothing in Other or cities).
  - Player (North America), A to B: only Fixed_LW_radar +1. The developer reports buildings destroyed in the region after its capture were counted, and that is all that rose: **the capture itself added nothing. No filter needed (step 2.4 not required).**
  - Cities: 0 everywhere again (matches D11).
  - **Open question:** Central-South Asia jumped from units 1 / buildings 0 to 16 / 11 between A and B (Security_Checkpoint 10, Army_Base 1, Army_Division 2, Air_Transport 3, Attack_Helicopter 5, Cruiser 1, Fighter 1, Spec_Ops_Helicopter 2, Submarine 1), all with Alive/NotMine 0. The developer should confirm this was real destruction (e.g. a strike), not a capture of CSA regions.
  - Other A-to-B changes are single kills (EU, RU Attack +1; MENA Destroyer +1; SSA Army_Division +1).
- 2.3: each faction file declares 71 `CT_L_<type>` ints, `CT_CitiesLost`, `CT_L_Other`, `CT_UnitsLost`, `CT_BuildingsLost` and the TEMPORARY string `CT_LastOther`; `CT_LossSetup()` is called from FOR BOTH. `Maps/Events/CasualtyTracker.txt` holds `CT_CountUnit`, `CT_CountBuilding`, `CT_CountLoss`, `CT_LossSetup`, `CT_ShowLosses`; `CT_Heartbeat` now shows the losses (D10). info.txt 0.2. The repetitive code was generated from the game's Units.txt by a throwaway script (not in the repo).
- Review: self-review + 1 independent round, no bugs. Fixed: ch15 citation for string building. Open risks for the test: A1 (`Destroyed inactive anything` parse), a long on-screen message during save, saving an empty `CT_LastOther`.
- Display deviation from the plan: one line, not two (a string can't span lines, ch15).
- Saves from the P8 build or earlier don't load with this build; new games only. From now on CT_ names are frozen (save compatibility).
- Q1-Q3 answered: filter captures in Phase 2 if they fire Destroyed (method = its own [DECISION], step 2.4); FEASIBILITY.md fixed; the game has only Blitz, Standoff and Conquest (P6 closed).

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
  - **P5:** POPULATION follows territory both ways (Central/South Asia 226.6M POPULATION vs 218.8M ORIGINAL after gaining land; Asia Pacific 154.8M vs 162.7M after losing land). ORIGINAL_POPULATION ignored the captures. (That it still counts deaths in starting regions now held by someone else is the ch17 definition, not observed; PHASE4_PLAN 4.2 checks it.) **Use ORIGINAL_POPULATION (vs INITIAL_ORIGINAL_POPULATION) for population lost.**
  - Message popups: closing one is fine; the next minute shows a new one.
- **Rules learned for Phase 2+:**
  1. Define blocks above their callers.
  2. Register every trigger from FOR BOTH, which is the only section and holds exactly ONE call (D27). New setups go inside `CT_FactionStart()`.
  3. Never save text values longer than ~100 characters.
  4. Gate player-facing messages with SelfID==PlayerID.
- Phase 4 note: use `STAT("INITIAL_POPULATION")` / `INITIAL_ORIGINAL_POPULATION` as the baseline (Scenario/LIB/Common.txt:2,6), not first-minute samples.

## Open items
- **Project goal (developer, 2026-12-18):** the mod is meant to show **both your own and your opponents' losses in a war**, so the player can judge the relative effectiveness of their fighting. Built in Phase 5: every faction reports its conflict totals each minute (5.4a, tested), and the popup shows each enemy's figures since its war with the player began (5.4b, awaiting its test). Population is read directly. D20: the player's own losses are not split by enemy.
- [DECISION] Live display vs end-of-war summary: still open, needed by Phase 6.
- Save risk: a save made with the probes may keep triggers that call CT_ probe blocks. Removing the probes file could break such saves. Use throwaway games.
- Multiplayer: a `Message` reaches every screen. Out of scope (single-player first).

## Next step
1. **Wait for the developer's 5.4b test results** (PHASE5_PLAN.md section 5, 5.4b). Check the popup's enemy lines against each enemy's own values, the player's `CT_ES*` / `CT_EF*` / `CT_EAtWar*`, and the display rule (A25: up to a minute of lag). Check that the AI blocks hold no `CT_ES*` / `CT_EF*`. If the map doesn't load, A32 (FACTION_NAME) is the first suspect.
2. After the go-ahead: **step 5.5a** (the end-of-war summary at conflict end and on Game_Finished, shown once via `CT_SummaryNo`, and the peacetime popup; PHASE5_PLAN.md 3.4).
3. Possible later [QUESTION]: shrink the end-of-war window with a faster CT_CheckWar timer. Later cleanup: remove the dead CT_CitiesLost++ branch in CT_CountLoss.
4. Still open, for a long game later: a surrender (A20, A23, Q11) and Game_Finished.
