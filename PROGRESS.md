# PROGRESS

## Current phase
Phase 0 complete: the developer reviewed the memo and approved option A plus decisions D1-D7 (recorded in CLAUDE.md). The Phase 1 plan was presented on 2026-12-18 and is **awaiting approval**. No mod code exists yet.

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

## Open items
- [DECISION] Live display vs end-of-war summary: still open, needed by Phase 6.
- Phase 1 plan items awaiting approval: mod name/folder, `CT_` prefix, a shared library in `Maps/Events/`, temporary English probe text, Atomic Earth only.

## Next step
Developer approves the Phase 1 plan. Then implement `info.txt`, the 10 Atomic Earth faction files, the skeleton library and the probe script, and hand over the test checklist.