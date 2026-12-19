# Phase 3 plan: nuclear warheads launched (APPROVED 2026-12-18; Phase 3 SIGNED OFF 2026-12-18)

Date: 2026-12-18. Status: **approved by the developer as written (2026-12-18). D15 takes the recommended option (same popup). Updated 2026-12-18 after P10: D14, D16, Q4 and Q5 decided (section 7); step 3.1b added (section 4).**

The source tags are the same as in `FEASIBILITY.md` and `PHASE2_PLAN.md`: [GAME], [DOCS], [TESTED], [SAVE].

## 1. Goal

Each faction counts the nuclear weapons **it launches**, one counter per missile type.

What counts as one:
- **D5:** a weapon counts when it's launched, as an expended resource, not when it detonates.
- **D13 (developer, 2026-12-18):** a MIRV counts as **one** launch, because it is one expended resource. The warheads it releases don't count separately.

Like Phase 2, Phase 3 counts the whole game. Scoping to one war is Phase 5. The display stays the temporary test popup, because the real display is Phase 6.

Phase 3 is done when the counts are correct after a small nuclear exchange.

## 2. What we know

**The launch event.**
- `Launched <missile>` is sent to the launcher's owner (ch16) [DOCS]. So each faction counts only its own launches, the same pattern as `Destroyed` in Phase 2.
- `on each Launched NUKE ->(string M)` gives the missile's definition name. Probe P2 saw `"500kt nuke_heavy"` (`Units/Missile_defs.txt:1959`) [TESTED].
- `Launched NUKE` without `EACH` is shipped (`Scenario/Main/Main-10/EVENTS/United States.txt:125`, `Main-1/EVENTS/United Nations.txt:31`) [GAME].
- `on each Launched NUKE` with a capture ran in P2 [TESTED].

**The missile list.** `Units/Missile_defs.txt` has 221 `[MISSILE]` entries [GAME]. About 111 of them are nuclear by `Type` or `Class`:
- `Type "Nuke"`: 94
- `NukeArtillery`: 2
- `TorpedoNuke`: 2
- `AntiAirNuke`: 4
- a few defensive or tactical types with `Class "UC_Nuke_Tac_Weapon"`

**MIRVs.** A MIRV missile names its warheads in its explosion line. For example, `"3x250kt ICBM"` has `Explosion "nuke_250" Heads 3 "250kt ICBM MIRV warhead" FakeHeads 2 "False ICBM Warhead"` (`Missile_defs.txt:6205`) [GAME].
- The 6 warhead entries are their own `[MISSILE]` definitions with `Type "Nuke"`:
  - `250kt ICBM MIRV warhead` (`:2701`)
  - `500kt ICBM MIRV warhead` (`:2752`)
  - `1M ICBM MIRV warhead` (`:2806`)
  - `500kt MRBM MIRV warhead` (`:2910`)
  - `250kt MRBM MIRV warhead` (`:2961`)
  - `100kt MRBM MIRV warhead` (`:3010`)
- The decoy, `"False ICBM Warhead"` (`:2857`), is `Type "Default"`, so `NUKE` probably doesn't match it.
- **[ASSUMPTION A6]** Nobody knows whether releasing the warheads fires `Launched` again. If it does, D13 means those 6 names must be skipped. Probe P10 settles this.

**What `NUKE` matches.** Ch16 lists `NUKE` as a filter [DOCS] but doesn't define it.
- **[ASSUMPTION A7]** It matches the nuclear types above. That may include defensive weapons such as nuclear-tipped interceptors (`AntiAirNuke`, `UC_Nuke_Tac_Weapon` ABMs) and nuclear torpedoes and depth charges.
- P10 records which names actually come through. That is also the input for Q4.

## 3. Design

### 3.1 Hook

`CT_LossSetup()` already registers the loss triggers from `FOR BOTH`. A new block, `CT_LaunchSetup()`, called from `FOR BOTH` in each faction file, registers:

```
on each Launched NUKE ->(string M) CT_CountLaunch(M)
```

It follows all the Phase 1 and Phase 2 rules:
- blocks are defined above their callers
- triggers are registered from `FOR BOTH`
- only ints are saved, plus short TEMPORARY debug names (`CT_LastOther`, `CT_LastOtherWarhead`)
- messages are gated by `SelfID==PlayerID`

### 3.2 Counters: **[DECISION D14] DECIDED 2026-12-18: option A, one per missile type**

How many types to cover, and how to group them. The steps in section 4 are ordered so that 3.1 and 3.2 don't depend on this answer.

| Option | What it is | Counters | Notes |
|---|---|---|---|
| **A. One per missile type** (recommended) | One `def int CT_W_<name>` per nuclear missile definition. The dispatch is generated from `Missile_defs.txt`, as in Phase 2. | ~105 (111 minus the 6 MIRV warheads) | Matches CLAUDE.md ("one counter per warhead type") and Phase 2's design. The popup only lists types with launches. |
| B. One per AI category | Basic Nuclear, Strategic Nuclear, Tactical Nuclear, SLBM, Small MIRV, Salted, Defensive Nuclear... (`AICategory` lines) [GAME] | ~8 | Short display, but less detail. Some missiles have 2 categories and some nuclear ones have none, so each name still needs a hand-picked bucket. |
| C. One per delivery system | ICBM, SLBM, MRBM, SRBM, cruise missile, gravity bomb, artillery, torpedo, defensive | ~9 | Readable. The bucket is picked by hand from each name. |
| D. A and a grouping | Per-type counters plus B or C totals | ~115 | Most detail. Most code. |

Whatever is chosen:
- a total, `CT_WarheadsLaunched`
- `CT_W_Other` for any name not listed, such as missiles added by other mods
- `CT_LastOtherWarhead`, the last such name (short, TEMPORARY)

Variable names need cleaning. Missile names contain spaces, brackets and leading digits (`"ICBM (50M Fusion)"`, `"3x250kt Light ICBM"`), so the generator maps them to `CT_W_` plus letters, digits and `_`, and checks for clashes. The names are case-insensitive (ch15).

### 3.3 Display (temporary)

The same 1-minute popup for the player's faction gets a second part: `| warheads launched N, <type> n, ...`, with only types above 0. **[DECISION D15]** Extend the Phase 2 popup (recommended), or show a separate popup?

The totals are built with the `Txt = Txt + "text" + int` form. The `def string ... + int` form showed blank numbers in Phase 2 [TESTED].

## 4. Steps (one mechanic each, each reviewed, each tested by you)

| Step | Change | Needs D14? |
|---|---|---|
| **3.1 Probe P10 (TEMPORARY)** | Every faction counts `Launched NUKE` events (`CT_P10Launches`) and, separately, those whose name is one of the 6 MIRV warheads (`CT_P10Heads`). It keeps the last 3 names seen, each in its own short string. Answers A6 and A7. | no |
| **3.1b Probe P10, EMP trigger (TEMPORARY)** | Add `on each Launched EMP ->(string M)` to P10 with its own counter, so we can see whether EMP weapons fire it and whether any missile fires both NUKE and EMP (a double count under D16). Cobalt, torpedo and artillery are already confirmed (P10 test 3). Test: an EMP weapon, a Nuclear ASAT (it has both nuclear and EMP explosions, so it is the likeliest double count) and a nuclear SAM/ABM. **Tested 2026-12-18: the ASAT fired both triggers (-> D17); a nuclear SAM came through NUKE only.** | no |
| **3.2 Total + MIRV rule** | Remove P10. Add `CT_WarheadsLaunched` and the two launch triggers (D16). No warhead filter: P10 showed releases don't fire `Launched` (A6 false; ch16 agrees). The EMP handler skips `Nuclear ASAT` (D17). The test includes one plain EMP weapon (not yet seen in-game) and one ASAT (expect +1, not +2). **Tested 2026-12-18: PASS (EMP +1, ASAT +1, ICBM +1; total 3).** The popup shows the total (D15). | no |
| **3.3 Per-type counters** | Add the counters for the chosen D14 option, generated from `Missile_defs.txt`, plus Other. The popup lists them. **Built 2026-12-18: 107 types (100 nuclear, 7 EMP-only), every missile with a Nuclear- or EMP-type explosion, minus `/* */`-commented definitions and the 7 MIRV warheads (any missile named after `Heads N`, including "1M warhead fusion"). Tested 2026-12-18: PASS (ASAT 1, cobalt ICBM 1, MIRV 1 then 2 after a reload, a bioweapon not counted, AI counted by type, Other 0).** | **yes** (A) |

## 5. Save compatibility (project rule 5)

- **P10 saves** won't load once P10 is removed. Use throwaway games, the same as P8 and P9.
- **Phase 2 saves:**
  - Loaded under Phase 3 builds, they won't count launches, because the new trigger is only registered at game start.
  - They may also **fail to load**: the shared display block will reference new globals (such as `CT_WarheadsLaunched`) that an old save doesn't define. This is **[ASSUMPTION A8]**, untested. If it matters, the display can read new globals only in a block that old saves never call. That would be a new [DECISION].
  - For testing, use new games.
- **Existing `CT_` names** stay frozen. Phase 3 only adds names.

## 6. Test checklist (per step; details come with each step)

**3.1, P10** (new Conquest game):
1. Launch one plain nuke, for example a bomber's gravity bomb or a single-warhead ICBM.
2. Launch one MIRV ICBM or SLBM (`3x...`, `6x...`).
3. If possible, fire one defensive nuclear interceptor.
4. Save after each launch.

I read the launch counts and names from the saves. The AI's launches are recorded too.

**3.2:** the same exchange. **Expect:** a MIRV adds exactly 1, a plain nuke adds 1, and the popup total matches what you launched.

**3.3:** the same exchange. **Expect:** each launched type appears with the right count, and nothing lands in Other.

**Always:** the save loads, and the counts keep rising after a reload. Check Conquest and Standoff.

## 7. Open items

- **[DECISION D13] ANSWERED:** a MIRV counts as one launch.
- **[DECISION D14] DECIDED (2026-12-18):** A, one counter per missile type.
- **[DECISION D16] DECIDED (2026-12-18):** two triggers, `Launched NUKE` and `Launched EMP`, feeding one counter block.
- **[DECISION D17] DECIDED (2026-12-18):** the EMP handler skips missiles that also have a Nuclear-type explosion (base game: `Nuclear ASAT`), so each launch counts once. Step 3.1b showed the ASAT fires both triggers.
- **[DECISION D15]** Put warheads in the same test popup as losses (recommended), or a separate popup?
- **[ASSUMPTION A6] FALSE** (P10, 2026-12-18): releasing MIRV warheads doesn't fire `Launched`. Ch16 says the same.
- **[ASSUMPTION A7] REPLACED by A11.** P10 showed `NUKE` skips the EMP ICBM.
- **[ASSUMPTION A11]** `NUKE` = explosion of the Nuclear type, `EMP` = explosion of the EMP type (ch15). The 7 EMP weapons have `Damage 0` explosions and are EMP; cobalt, salted, HGVs and defensive nukes use ordinary nuclear explosions and match `NUKE`. Step 3.1b tests it. **P10 test 3 (2026-12-18): cobalt bomb, cobalt ICBM, Nuclear Torpedo (`Type "Torpedo"`) and Nuclear Artillery (no Class) all matched `NUKE`, so A10 (class-based) is false.** Army_Division and Army_Base fire Nuclear Artillery automatically (Units.txt:5611, 6297), so those counts will be high.
- **[ASSUMPTION A8]** Phase 2 saves may not load with Phase 3 builds (section 5). Moot for testing: tests always use new games (developer, 2026-12-18).
- **[ASSUMPTION A12]** ch03 says an explosion is Nuclear with "Damage > 0 with PollutionSize". Every chemical and biological explosion has Damage > 0 and `PollutionSize 0`. We read `PollutionSize 0` as no pollution (ch03: it defaults to 0, and CHEM/BIO are their own event types), so those weapons are not listed. If the game reads it the other way, a chemical launch shows up under Other in the popup. The 3.3 test fires one to check.
- **[ASSUMPTION A9]** A salvo (`Launch 4` on a weapon) fires one `Launched` per missile. The 3.2 test checks it.
- **[QUESTION Q4] ANSWERED (2026-12-18): yes, count them, per type.** Do defensive nuclear weapons count as "warheads launched"? These are nuclear-tipped interceptors (ABM and SAM), nuclear torpedoes and depth charges, and nuclear artillery. Recommendation: count everything `NUKE` matches and show it per type, so they can be told apart.
- **[QUESTION Q5] ANSWERED (2026-12-18): EMP counts (D16); chemical and biological don't.** Should chemical, biological and EMP weapons count? CLAUDE.md scopes Phase 3 to nuclear warheads. EMP missiles are `Type "Nuke"` (e.g. `500kt_SLBM_EMP`, `Missile_defs.txt:11532`), so `NUKE` probably includes them. Recommendation: nuclear only, EMP included because it's a nuclear warhead; leave chemical and biological out.
