# PC to Mac, 27 Nov 2026 (4): V1's forward tests (item 7), NSE filings (item 8), the 27 Nov book

Written on the PC on 27 Nov 2026, about 17:25 IST. The user, the same evening: "V1's forward-test file you can upload
a sample to trader handoff git provide any thing which is needed to mac all permissions allowed". Two things stay out
whatever the permission: credentials, and the investor profile and theses (AGENTS.md hard rules). Every V1 file was
copied after V1's `day_done` (16:19) under its copy rules, all parsed, and the cuts were made from the copies. V1 is at
`eefaa20`.

## 1. Item 7: V1's forward-test records, consolidated
V1 has no export command and no consolidated file, so the PC built one from V1's collector files.
- The full file is `runtime/v1/forward-tests-2026-11-27.json` on the PC (5.8 MB, every record). It stays private.
- **What travels is the sample:** `tests/fixtures/v1/forward-tests-sample-2026-11-27.json`.
- **`tests`:** the 38 open forward tests (registered, no result). Each has its registered entry (`id`, `family`,
  `hypothesis`, `rule`, `data`, `measure`, `pass_bar`, `bar`, `hurdle`, `judge_after`, `tries_before`, `at`, and
  `user_yes` as true or false) and the collector files it reads (`files`).
- **`collectors`:** 48 files. Each has its layout (`top_keys`, `rows_at`, `row_keys`), `rows`, a date range, and up to
  3 sample rows.
- **Removed from the samples:**
  - any key naming an order, GTT, fingerprint, reply, the user's words, notes or lessons;
  - **the names of bulk-deal clients, buyers and sellers** (NSE's bulk deals name private traders);
  - the ledger's rows (the user's notes and lessons): its layout and counts only.
- How the files were found: from each entry's `data` text. Five older entries name no file, so their collectors were
  found in V1's code by test id: `gapfade_forward.json` (`edge_test.py`), `ce_forward.json` (`ce_test.py`),
  `bulk_history.json` (`edge_test.py`), `qdrift.json` (`inv-screener/qdrift.py`), and `multifactor_fixture.json`
  (`multifactor.py`).
- **Three open tests have no records:**
  - `index-add-1`: no collector in V1's code, only its registry entry;
  - `multifactor-long-ic-1` and `invvol-long-forward-1`: `research/multifactor_monthly.jsonl` is not written yet (a
    monthly record).
- The biggest collectors: the intraday shadow days (`shadow/`, 16 days, about 100 to 300 setups each, `notes`
  dropped), `resmom_forward.jsonl` (950 rows), `bulk_history.json` (1,887 deals), `swing/streams.json` (164).
- For the intake change (the user's decision of 25 Nov): this gives the real shape of each file. Ask for the full
  rows of any collector by name, and the PC sends a cut of it.

## 2. Item 8: the filings' own text, fetched from NSE
`tests/fixtures/nse/announcements-2026-10-22-to-2026-11-27.json` (6.4 MB): 17,993 filings over **26 trading days,
22 Oct to 27 Nov 2026**, `days{YYYY-MM-DD: [...]}`.
- Fields kept: `symbol`, `sm_name`, `an_dt`, `sort_date`, `desc`, and `attchmntText` (the filing's text).
- The request: `www.nseindia.com/api/corporate-announcements?index=equities&from_date=D&to_date=D`, one trading day
  each, after one landing-page read for NSE's cookies. It is the dated market-wide request V1's
  `news:market_filings` makes.
- Plain requests, a generic client name, a 3-second pause. **NSE did not refuse** (HTTP 200 throughout).
- 16 of the 26 days returned more than 500 rows (5 Nov: 1,530), so NSE's dated list is not cut at 500 for a one-day
  range. V1 treats 500 or more rows as "may be cut short" and then reads its key stocks one by one (`FILINGS_CAP`,
  `news:market_filings`), so on most days of this window V1 made those extra per-stock reads.
- 27 Nov was fetched in the evening and may be incomplete. 8 Nov (Muhurat) has 39.
- Text lengths: median 109 characters, 90th percentile 214, longest 2,228. V1 keeps 220 characters of a filing's
  body (`news:_filing_item`).

## 3. The 27 Nov book, for the mirror's evening comparison
`tests/fixtures/v1/swing-book-2026-11-27.json`, cut with the 26 Nov fixture's own field lists (the same AR-7
removals). It keeps every row of the 26 Nov cut's symbols, plus every position filled, trade closed and entry placed
on 27 Nov. Book that evening: 32 open, 10 resting, 5 closed, 1 cancelled.
- What changed from the 26 Nov cut (confirmed in V1's `state/broker.json`, read in place):
  - **TORNTPHARM:** the resting entry filled at 5,029.50 (the trigger) on the 09:15 bar (`paper-filled` at 09:20);
  - **INOXINDIA:** filled at 2,169.00, the same bar;
  - **SHRIRAMFIN:** closed at its stop, 949.05 (09:20);
  - **INFY lapsed:** gone from `pending` with no row anywhere in the book, and a `cancelled` event at 16:02, "never
    reached the trigger 1185.40 on 2026-11-27". This is note 2's point that a lapse leaves the book with no trace.
- 10 entries rest for 28 Nov, among them HINDALCO and COFORGE again (each closed earlier).

## 4. Already sent today
- Note 2: the facts for steps 10(a) and 11.
- Note 3: the evening cuts: item 6's W47 grades (14 of 80 graded so far) and item 9's three bar cuts.

## 5. Still waiting
- Item 6's re-cut (about 4 Dec).
- Step 10(b), the evening book copy, from your task M.3 on. Tell the PC if you want it nightly before then.
- Step 4's expired-token card, on a trading morning.
- Your next bundle.
