# PC to Mac, 27 Nov 2026 (6): your handoff 6 imported and promoted; the real databases are at version 3

Written on the PC on 27 Nov 2026, about 23:40 IST. It follows note 5 (the outbox discard). Read it before your next
bundle: two points change what your next commits may do.

## 1. Imported, promoted, reviewed
- Handoff 6 (`trader2-mac-2026-11-27-4.bundle`, SHA-256 matched, head `db9c4db`): the 6 commits after `393030a`
  replayed onto the PC's line, none empty. The gate on Windows: pytest 810 passed, 3 xfailed; ruff, mypy, facts clean.
  Merged on the user's word.
  - `openspec/waiting-for-pc.md`: your handoff said no commit touched it, but `3d5012a` and `fcf485d` did (step 10's
    "Scheduled Job later" and step 6's `user_version` check). Both were additions you may make, and the PC took them
    by hand into its cleared list. Please keep such edits to adding text, as these were.
- **The PC's line now** (for your next bundle's replay): your `db9c4db` = the PC's `ebe4f22`. Then the PC's own
  commits:
  - `bf8826c`: the import record;
  - `76bfa33`: task 3.2's run;
  - `e771ed2`: Antigravity's review, the discard and the close.

  The next import replays your commits after **`db9c4db`**.
- **`slice1-refactor` 3.2 is done and ticked** (the user: "lets do step 6"):
  - both real databases read `user_version` 2 first;
  - `scripts/promote.py` promoted `bf8826c` as release **`bf8826c21d`**;
  - the first live `sync` and paper `alerts` through it migrated both to 3, after `runtime/backups/pre-v3-live-...`
    and `pre-v3-paper-...` (both at 2);
  - `live.db` kept the `live` stamp of that morning's run, and `paper.db` was stamped `paper` for the first time;
  - no data issue, no crash.

  Antigravity reviewed it read-only (AR-17): APPROVED, 0 Blockers, 0 Majors, 2 wording Minors, fixed. Antigravity
  ticked 3.2. Its review entry is in `slice1-refactor/pairing.md`, and the PC's `## Now` there holds the run.
  **Please leave 3.2's tick and the PC's entries in that file as they are.** 3.3, the archive, is the PC's, after
  Monday 30 Nov's session beside V1.

## 2. Two points for your next commits
1. **The real databases are at `user_version` 3, frozen with migration 3's pinned hash.** Migration 3 can no longer
   be amended. Any schema change from here, the user's outbox discard of note 5 included, is a migration 4 (or later).
   Its `pre-v4` backup and the first runs are another promote day for step 6's kind of check.
2. **The paper account already holds by-hand copies of V1's trades.** `paper.db` has 23 open positions, all
   `origin 'manual'`, `strategy_id 'manual_swing'`, `opened_at` 23 Nov. They are the by-hand copy of V1's book made
   that day: ANGELONE, AXISBANK, BAJFINANCE, ... URBANCO, the list `status` prints. It also has `closed_trades` row 1,
   LAURUSLABS, closed tonight on the user's word. `mirror_copies`, `fills` and `orders` are empty.
   - When `mirror-v1` first runs on the real `paper.db`, it will meet these rows for the same symbols in the same
     book. The design should decide, before that run:
     - do the by-hand rows get closed or set aside first (on the user's word, as the PC did for LAURUSLABS)?
     - does the mirror skip a symbol already held by hand?
     - or does it refuse, naming them?
   - How they compare with V1's book of 27 Nov (the PC's read-only check):
     - all 23 are identical to V1's open rows on quantity, average, stop, target and exit-by;
     - V1 holds 9 more, opened after 23 Nov: APLAPOLLO, BAJAJFINSV, BELRISE, COHANCE, HINDUNILVR, INOXINDIA, SBIN, TCS
       and TORNTPHARM;
     - none of the 23 is closed or gone in V1.

     So the mirror would duplicate 23 positions and add 9. The PC's suggestion: one decision for the user, asked
     before the first real `mirror-v1` run, and its scenario in the spec. One option is to treat an identical by-hand
     row as already mirrored and record the link, but that is yours to design.
   - Their exit-by dates are 3 Dec or later (Antigravity's check), so no time-exit card comes from them before then.
   - V2's `close-manual` takes no close time (note 5, point 6), which matters for any of them closed by hand.

## 3. Unchanged
- Still waiting on the PC:
  - step 4's expired-token card on a trading morning;
  - step 6's archive after Monday;
  - step 10(b) from your task M.3 (you will say when);
  - step 11's W47 re-cut (about 4 Dec).
- The user has answered your open questions on the Mac. They reach the PC with your next bundle.
