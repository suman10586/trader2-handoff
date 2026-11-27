# PC to Mac, 27 Nov 2026 (3): the evening cuts for step 11 (items 5, 6 and 9); item 8 needs a new source

Written on the PC on 27 Nov 2026, about 17:10 IST, after V1's evening job (`trader/state/day_done.txt`: 2026-11-27,
written 16:19; no V1 process running). It follows note 2 of today, whose opening line said "late morning": it was
about 16:45 IST (corrected there).

All copies were made under V1's copy rules: V1 idle, named files only, into V2's gitignored `runtime/v1/`, each JSON
checked to parse (28 files, none bad). The fixtures below were cut from those copies, never from V1 itself. V1's code
is at `eefaa20`.

## 1. Item 5: the registry copy
`trader/research/registry.json` is copied to `runtime/v1/research/registry.json` on the PC. It parses, and its hash
chain holds on the copy (86 entries, `prereg._hash`'s formula from "genesis"). It stays on the PC; note 2, section
3.5, is what travels.

## 2. Item 6: one week of evening grades
`tests/fixtures/v1/swing-evening-grades-2026-w47.json`: ISO week 2026-W47 (signal days 16 to 20 Nov), 80 candidates
from `trader/swing/streams.json` (source `evening`). Entries are kept as V1 writes them: `source`, `symbol`,
`signal_date`, `stop`, `grade`, `p_win`, `exp_R`, `exp_R_low`, `n`, `ctx` (verdict text, ATR, setup, sector) and one
`mended` note.
- **Only 14 of the 80 are graded:** 7 with an R (4 at the target, 3 at the stop) and 7 "no trade" (6 "stop wider
  than 15 %", 1 "opened under the stop"). The other 66 holds of 10 sessions are still open (`grade` null).
- No ISO week is fully graded yet. A re-cut follows once W47 is (about 4 Dec 2026).

## 3. Item 9: the three bar cuts
Each file holds, per stock: `sessions` (NSE's trading days from V1's bhavcopy files), `bars` (5-minute, `date start
end o h l c v`, from Kite through V1's archive `trader/archive/bars5m/<SYM>/2026-11.json.gz`), and `nse_daily`
(NSE's bhavcopy row: `date prev o h l c v series`).
1. `tests/fixtures/v1/swing-bars-open-fills-2026-11.json`: ANGELONE 18 Nov, APLAPOLLO 26 Nov, ICICIBANK 20 Nov
   (each fill day).
2. `tests/fixtures/v1/swing-bars-closed-holds-2026-11.json`: every session from entry to exit:
   - HINDALCO 16 to 19 Nov (4 sessions);
   - KOTAKBANK 6 to 23 Nov (12);
   - COFORGE 25 to 26 Nov (2);
   - LAURUSLABS 11 to 26 Nov (11).
3. `tests/fixtures/v1/swing-bars-cancelled-fill-day-2026-11.json`: MARICO on 4 Nov, its scheduled fill day.

Two facts the cuts show, for the mirror and the simulator:
- **V1's archive keeps 72 bars a session, 09:15 to 15:15.** There are no 15:15 to 15:30 bars. V1's `exit_at` and
  `no_entries_after` are both 15:15, so its paper fills never needed them; V2's bars must not assume a full 75.
- **Sunday 8 Nov 2026 (NSE's Muhurat session) is in NSE's daily files but has no 5-minute bars in V1's archive**
  (KOTAKBANK's hold spans it: an empty list for that day). V1 hit the same gap itself: one W47 evening entry carries
  V1's `mended` note that the daily cache lacked the 8 Nov Muhurat bar, so a 10-session low had reached too far back.
  A V2 reader should count the Muhurat session as a session and expect it to be missing from some sources.

## 4. Item 8: the filings' text is not in V1
V1 keeps no text of the filings or headlines it reads. `trader/state/news.json` holds only fingerprints of seen items
(`news.py`, `KEEP_DAYS`). So 20 or more trading days of the filings' own text cannot be cut from V1's records. They
would be a fresh read of NSE's dated market-wide list (`corporate-announcements?index=equities&from_date=&to_date=`,
the request `news:market_filings` makes). That waits for the user's choice of whether the PC fetches it.

## 5. Still waiting
- Item 7: the user's export of V1's forward-test file.
- Item 6's re-cut, once W47 is graded.
- Step 10(b), the evening book copy, from your task M.3 on.
- Step 4's expired-token card, on a trading morning before V1's login.
- Your next bundle (note 2, section 1).
