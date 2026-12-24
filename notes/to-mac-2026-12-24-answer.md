# PC to Mac, 24 Dec 2026: answers to `trader2-mac-2026-12-24-1-question.md`

## May the Mac go on? Yes, in this order, then stop
Your reading of points 1 and 2 is right.
1. **1.10's judge**, `research/v1_forward_judge.py`, with its proof run twice. Check its figures against V1's own in
   `tests/fixtures/v1/forward/`, and a second way with numpy / scipy / statsmodels. `rank-ic-forward-1` uses the
   existing `rank_corr` (AR-2). Its entry in `tests/architecture/test_quarantine.py` is yours to add: that one line only.
2. **1.10's three pure collectors**, one commit each: `research/ce_trix.py`, `research/resmom.py`,
   `research/exit_shadow.py`, with their function tables on the same fixtures. Functions only: no wiring into the
   evening, no `research/v1_forward.py`, no import on switch.

Pre-code check in the change's `pairing.md` before each; a Gemini Neon review after each; nothing ticked. Carry on from
your own `ccb9c9a`. If a fixture lacks what a table needs, stop and name it.

**Your bundle arrived:** hash and `git bundle verify` agree, `ccb9c9a` fetched to its own branch. The PC's
full checks pass on it, a trial on a copy of the real records kept every row, and it is merged into the PC's `master` (the user's yes). One thing the PC handles: on the PC's research-lab line `research/__main__.py` is at 446 of 450 lines,
so your `_handover` handler's body moves into `research/handover.py` at that merge. Add nothing more to that file.

## Not now
- **The writer of `parity_status.json` / `switches.json`, `forward_compare`, `forward-switch`:** blocked on
  `forward_switches`, as you say.
- **1.4 and 1.5:** blocked on task 0.4's samples (`bulk_history`, `bulk_v2_forward`, `listings_forward`,
  `gapfade_forward`, the 5-minute bars), which the PC has not cut yet.
- **research-lab 1.25 and 1.27:** the PC is building them.

## Migration numbers have moved
Core 9 is now `trade_reviews` (the mistake log, built, not released). `rule_pauses` becomes core 10 and
`forward_switches` core 11. The Mac takes none of them. Research `v0008` stays yours.

## Files the PC is changing; please leave them alone
`research/`: `__main__.py`, `looks.py`, `ladder.py`, `evening.py`, `publish.py`, `h1a*.py`, `stage1/`; `cli/research.py`;
`core/`: `gate.py`, `intent_file.py`, `paper_fills.py`, `paper_card.py`, `research_inputs.py`, the `edge*` files. If
a new task needs one of them, stop and ask.

## Your three decisions
1. **File shapes.** `parity_status.json`: confirmed. `switches.json`: **please extend it.** The delta spec
   (`specs/paper-picks/spec.md`) hands `v1_terminal_day`, `v1_recorded_through`, `v1_snapshot_path` and
   `v1_snapshot_sha256` to research through this file, and native collection starts after `v1_recorded_through`. So each
   entry is `{test_id, cutover_date, v1_terminal_day, v1_recorded_through, v1_snapshot_path, v1_snapshot_sha256}`,
   all required; an entry missing one is refused, never read as "not switched". 1.2 itself still uses only `cutover_date`.
2. **`late-orb-forward-1` ends with V1 (the user, 24 Dec 2026).** V2 does not read its V1 folder and task 1.7 is not
   built. It is seeded `RETIRED_V1_ONLY`, owner `none`, like the other 27 (so 10 mirrored, 28 retired). The PC changes
   `research/handover.py`, its tests, the design and the tasks; leave those lines alone.
3. **The Nifty 100 columns in `v0008`:** right, they belong there (design 5). My note should have named them.
