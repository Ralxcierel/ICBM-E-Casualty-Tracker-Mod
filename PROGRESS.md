# PROGRESS

## Current phase
Phase 0 (Recon): memo written, **awaiting developer review**. No mod code exists yet.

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

## Open items (verbatim from FEASIBILITY.md "Decisions for you")
- [DECISION] D1 hook approach (recommend option A, faction files)
- [DECISION] D2 maps and modes (Atomic Earth first? Blitz unsupported?)
- [QUESTION] Is a game-time "every 60 s" OK for Phase 1?
- [DECISION] D3 add probes P1-P6 to Phase 1?
- [DECISION] D4 building list; how cities count
- [DECISION] D5 warheads: launched, detonated, or both
- [DECISION] D6 population measure (pending P5)
- [DECISION] D7 do captured units count as lost?
- [DECISION] From CLAUDE.md: conflict definition, display mode, single-player vs multiplayer

## Next step
Developer reviews `FEASIBILITY.md` and answers the decisions. Then the Phase 1 plan (skeleton, plus probes if D3 is yes).
