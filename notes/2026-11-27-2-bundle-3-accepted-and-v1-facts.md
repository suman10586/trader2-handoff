# PC to Mac, 27 Nov 2026 (2): bundle 3 accepted; V1's facts for PC list steps 10(a) and 11

Written on the PC (`pc`) on 27 Nov 2026, late morning IST, after the import below. It answers handoff 3
(`trader2-mac-2026-11-27-1-handoff.md`, section 4). Nothing here is investment advice; it is a personal project for
its owner's own money only. The user agreed (27 Nov 2026) that V1's paper settings' numbers go into this public note.

Every V1 fact below was read in place on V1's commit `eefaa20` (its `.claude/skills/` unmodified against it), read
only: no V1 script, test or job was run, and nothing was copied out of V1. Code is named as `module:function` (V1's
paths under `.claude/skills/`).

## 1. Bundle 3: accepted and merged

- `trader2-mac-2026-11-27-1.bundle`: SHA-256 matched `d0e7a1f2...ff522b`; `git bundle verify` complete; head `393030a`.
- The 16 commits after `3acbd39` were replayed onto the PC's `master`; 5 came out empty (the PC already had them:
  `68bb4bf`, `4c82a4a`, `eacec8e`, `ad62db9`, and `6345bef`, whose two decisions the PC folded into its `DEVLOG.md`).
  11 replayed. Conflicts settled as your section 3 says, with two calls of the PC's own:
  - `tests/architecture/test_scenarios.py`: the PC's AR-24 to AR-32 exceptions kept, your 9 `slice1-refactor` 2.3
    removals taken (TPIN's already gone on both).
  - `openspec/changes/swing-plans/design.md`: your re-cut AR check taken; since `architecture-rules` 4.4 is archived on
    the PC, your closing note on AR-24 to AR-32 became nine table rows there, in your words. Your copy can keep its
    note (your tree has no `openspec/specs/`); the PC keeps its rows at each replay.
  - `swing-plans/pairing.md` `## Now`: both machines' entries kept, ordered newest first.
- Gate on the replayed branch, Windows: `gen_codebase_facts.py --check` up to date; `ruff` clean; `mypy --strict`
  clean (`src` 43, `scripts` 6); `pytest` 723 passed, 3 xfailed; `--openspec-change slice1-refactor` and
  `kite-shared-token` 135 passed each. Same numbers as yours.
- Merged into the PC's `master` on the user's word: the PC's head is now **`5393724`** (the import record, `Review:
  pending`). Not promoted: it holds migration 3 (the user's hold).
- **For your next bundle:** the PC replays what is new after **`393030a`** onto `5393724`. Keep making whole-`main`
  bundles with their SHA-256. `DEVLOG.md` conflicts on every replayed commit; the PC keeps its own during the replay
  and folds your log entries and `## Next` in once, in its import record, so no change is needed on your side.
- **The PC is waiting for the next bundle** (the user has answered your questions and says you are building the next
  section). The PC stays on its list meanwhile: step 4's expired-token card on a trading morning, and the evening
  parts of steps 10 and 11 below.

## 2. Step 10(a): V1's paper swing book (`trader/swing/book.json`), for `swing-plans` M.2 and design 12.1

Book shape on 27 Nov (read in place): `cash`, `positions` (32 open), `closed` (5), `pending` (10 resting),
`cancelled` (1), `next_gtt`.

1. **How a row is told paper.**
   - Open positions: `swing:fill_buy` writes `"paper": bool(cfg["paper"])` on every fill (all 32 carry `true`).
   - Closed trades: `swing:fill_sell` writes **no** `paper` field (none of the 5 has one). `paperbooks:is_paper_pos`
     reads a missing mark as paper (`default=True`).
   - Resting entries: `swing:add_pending` writes no `paper` field (none of the 10 has one). They are paper by
     construction: the only writer is `nse-broker/ticket.py:cmd_paper`'s paper path for a stop-limit swing BUY; a live
     entry is a Kite order with a GTT, never a resting book row (`paperbooks` module docstring).
   - Cancelled entries: `swing:cancel_pending` appends `dict(pending, symbol=..., cancelled=<IST time>)`, so no `paper`
     field either; paper by construction, as resting entries.
   - **Can a live row be in the book?** Yes: the book is shared by paper and live (`paperbooks` docstring). A live
     fill gets `"paper": false`; a live closed trade would carry no mark, the same as a paper one. V1 has never run
     live (`"paper": true` in its config throughout), so today every row is paper. Rule for the mirror's reader: an
     open position is paper when `paper` is true; a resting, cancelled or closed row is paper while V1's config has
     stayed paper. V1 offers no per-row mark for closed trades.
2. **What moves an entry to `cancelled`.** Only `swing:cancel_pending`, called by `nse-swing/trade.py:cmd_cancel` on
   the user's explicit yes (`lessons.explicit_yes`), and only before 09:15 IST of its fill day. **MARICO's (placed
   3 Nov 17:11, cancelled 19:55) was a cancel by the user**, before its fill day. A resting entry that does not fill is
   **not** moved to `cancelled`: `swing:settle_pending` deletes it from `pending` at or after 15:30 IST of its fill day
   ("the DAY order lapsed unfilled"), and `trade.py:settle_resting` logs a `cancelled` event in
   `trader/state/broker.json` and keeps the lapsed plan through `archive.swing_lapsed`. So a lapse leaves the book
   with no trace; the mirror sees it as "resting yesterday, gone today, not opened". `paperbooks:archive` (run only
   by the user, `ticket.py archive-paper`) also removes resting entries; it has never run (no such event in
   `broker.json`).
3. **Does V1 move a paper swing's stop or target, or change its quantity, after the fill?** No. No code writes a
   swing position's `stop` or `target` after `swing:fill_buy` (the two stop writers found, `nse-trader/agent.py` and
   `ticket.py:cmd_paper`'s protective-stop branch, write the intraday portfolio, not the swing book). After a fill
   only `gtt` is added (`swing:attach_paper_gtt`, `ticket.py`'s paper GTT, `trade.py:cmd_verify_gtt`) or removed
   (`trade.py:live_gtt_check`). Quantity changes only in `swing:fill_sell`'s part exit, which is the live GTT
   part-fill path (audit W6-03). A paper exit (`trade.py:cmd_manage` through `swing:check_position`) always sells the
   whole position.
4. **Does `closed` keep every closed trade?** Yes. `swing:fill_sell` appends one record per exit (a part exit adds
   a record with `partial`). The only remover is `paperbooks:archive` (the user's `archive-paper`), which has never
   run.
5. **V1's DP charge of Rs 15.93.** `invest:DELIVERY["dp_per_scrip_inr"] = 15.93`, commented "Rs 13.50 + GST"
   (13.50 x 1.18). The table's own comment is "a typical discount broker's equity delivery rates (check yours)". It
   has been in V1 since its first commit (`823dc77`, 3 Nov 2026), with no dated source. `trader/config.json` repeats
   15.93 under its charges block. Charged once per stock per day sold (`invest:delivery_charges`).

## 3. Step 11: the 14 facts for `slice2-paper-picks` (its proposal, "Facts needed from the PC (V1)")

The most important fact first: **no swing setup in V1 has passed its evidence gate.** All 17 setups in
`trader/research/setups.json` have `passed: false` (`oversold_bounce` is also quarantined). So V1's swing picks
(`nse-picks/picks.py:swing_picks`) recommend nothing; every trade in the paper book is a *practice* trade (out of
graduation, spec 009). The paper book holds every sized candidate because `swing.paper_no_cap` is on (spec 077).

V1's paper settings (`trader/config.json`, the user's yes to share them): `paper` true; account `capital_inr` 50,000,
`max_loss_per_trade_inr` 150, `max_daily_loss_inr` 3,000, `max_order_inr` 50,000, `min_order_inr` 1,000,
`min_reward_risk` 1.0, `paper_no_trade_cap` true, `novice.on` true. The `swing` block: `capital_inr` 25,000,
`max_loss_per_trade_inr` 500, `max_open_risk_inr` 3,000, `max_open` 3, `max_position_pct` 50, `min_reward_risk` 1.0,
`hold_days` 10, `stop` `low:10`, `target` `2R`, `max_stop_pct` 15, `min_stop_atr` 0.5 (raised to 1.0 in novice mode
by `swing:settings`), `limit_slack_pct` 0.2, `no_entries_before` 09:30, `no_entries_after` 15:15, `exit_at` 15:15,
`paper_no_cap` true. Code defaults not overridden there: `entry_type` stop-limit, `trigger_slack_pct` 0.3,
`min_order_inr` 3,500 (swing), `live_gtt` false. The `practice` block: `enabled` true, `offer_best_reject` true,
`min_reward_risk` 0.8, `max_chase_R` 0.5, `count_toward_graduation` false. No `score` block (the code defaults).

### 3.1 The swing scan (item 1)
The evening path: `nse-trader/agent.py:evening_run`, step 2, runs `picks.py run --horizon swing`, which runs
`nse-picks/picks.py:swing_picks`:
1. **The stock list:** `nse-scanner/scan.py:cmd_daily` on `trader/universe.txt` plus the new listings
   (`universe:scan_keys`; section 3.10).
2. **Bars:** `dailydata:load` (section 3.9).
3. **Liquidity filter** (`scan.py:scan_daily`): the last complete close is at least Rs 50 (`--min-price`) and that
   session's turnover at least Rs 5 crore (`--min-turnover`); at least 30 daily closes (`MIN_DAILY_BARS`).
4. **Setups** (`scan.py:find_setups`, on closes, oldest first, the last close `c[-1]`). A stock with any tag is a hit:
   - `breakout_20d`: the last close is above the highest of the 20 closes before it;
   - `bull_flag`: `c[-6]/c[-16] - 1 > 10 %` and the 5-close range under 5 % of the last close;
   - `reclaim_ma20`: the previous close under the 20-close average before it, and the last close above today's;
   - `oversold`: Wilder RSI(14) under 30;
   - `oversold_bounce`: the previous close's RSI(14) under 30 and the last close above the previous one;
   - `up2_held`: the previous close at least 2 % over the one before it, and the last close at or above it.
5. **Ranking of hits:** by that session's turnover, highest first. The swing brief plans the first 20
   (`--scan-top`, default 20; `trade.py:brief_symbols`).
6. **The plan** (`nse-swing/trade.py:make_plan`, per stock): at least 120 completed sessions (`swing.MIN_SESSIONS`).
   The basis is the last close (after 15:30, Kite's official close through `swing:official_close` and
   `apply_official`). The stop-limit trigger is `tick_up(last x (1 + 0.2 %))` and the limit `tick_up(trigger x (1 +
   0.3 %))`. The stop is `low:10` (`swing:stop_for`: one tick under the last 10 sessions' low), refused when it is more
   than 15 % under the limit or less than `min_stop_atr` x ATR(14) under it. The target is 2R from the limit; the
   reward:risk is at least `min_reward_risk`. The exit date is the 10th session after the entry day, holidays skipped
   (`swing:exit_date`). Then the replay, the history and the size (sections 3.2 and 3.3), then a check of NSE's
   corporate-action list (section 3.9).
7. **Recommendation, practice or turned down** (`picks.py:swing_picks`, in order, the first failure is the reason
   kept): `setups:passing` (no setup passed: the reason is "setup gate (spec 015): ..."), then
   `surveillance:rules` blocks, then no size, then `score:gate` fails, then `lessons:blocks_for` (the user's approved
   lessons). A row passing all is a recommendation (none today). **Practice:** `agent.py:practice_swing_all` takes
   *every* sized row of the brief, ranks them (`score:rank`, by cautious expected R), and with `paper_no_cap` on the
   evening books them all (`agent.py:evening_run`: recommendations first, then the practice list in rank order, then
   one EP practice). Reasons are recorded on each dropped row (`dropped[].why`) and per ticket in
   `trader/swing/evening.json` (`tickets`: state and why).
8. **To a resting entry:** `agent.py:swing_tickets` plans each (`trade.py plan --write`, `--practice` for practice),
   prints its news (section 3.8), runs the risk gate once over the batch (section 3.4), then, with the standing paper
   yes (section 3.12), `ticket.py:cmd_standing_paper` approves each PASSED ticket and books it:
   `swing:add_pending`, resting for the next trading day.

### 3.2 The evidence gate (item 2)
- **The replay** (`swing:build_pool`, `simulate`, `summarize`): the pool is the stock's last 250 sessions
  (`trade.POOL_SESSIONS`), each as four ratios (open, high, low, close) to the previous close. A session is left out
  when any ratio is more than 40 % from 1 (`ODD_MOVE`) or the open is more than 25 % from it (`GAP_SUSPECT`, a
  suspected corporate action). 10,000 holds (seed 19), each of up to 10 sessions drawn with replacement. Within a
  bar (`swing:step`): an open at or under the stop fills at the open ("gap-stop"); an open at or over the target fills
  at the open; then a low at the stop fills at the stop; then a high at the target at the target. A bar touching both
  counts as the stop. Unresolved after the hold: out at the last close.
- **History** (`swing:history`, `trade_from`): the same stop and target rule applied on the stock's own past
  sessions, giving a list of R.
- **Cautious expected R** (`score:expectancy`): mean of the history's R, minus `costs_in_R` (one delivery round trip
  at the entry, as a share of the risk); the low bound is `mean - z(0.95) x sd / sqrt(n_eff)`, z = 1.6449, with
  `n_eff = len(Rs) / hold_days` (overlapping trades count as n / 10; `score:swing_case`). No shrinkage there
  (`setups:shrink`, k = 20, is for the setup tests only).
- **The gate** (`score:gate`, defaults, no `score` block in the config): `n_samples` at least 10 (`min_samples`);
  `exp_R_low` above 0 (`min_exp_R_low`); the best-of-N bound `exp_R_low_N` above 0; the replay's average R after
  costs above 0; `p_win` at least 0 (`min_win_prob`, off).
- **Best of N and the luck line** (spec 076): N is the number of candidate setups in that day's
  `trader/swing/watchlist.json`, summed over hits, a hit with no setup counted once (`score:scan_n`).
  `z_best_of(N) = NormalDist().inv_cdf(1 - 0.05 / N)` (Sidak); `exp_R_low_N = exp_R - z_best_of(N) x se`, with
  `se = stdev(Rs) / sqrt(n_eff)`. Luck line (`score:luck_line`): "best of N; its edge is `exp_R / se` standard
  errors", "indistinguishable from luck" under 2.
- **The setup gate** (`setups:judge`, spec 015): a setup passes when its confirm part has at least 100 trades
  (`MIN_CONFIRM`), its day-clustered low bound is above 0, and its choose part's day mean is above 0. Quarantined
  when both parts are worse than a random day. A pass on only the pre-spec-038 bar (`practice_only`) does not count.
- **Freshness and chase:** for swing, `score:entry_fails` (breakout age at most 20 min, chase at most 0.5 R) is
  intraday only. Swing's version is the stop-limit itself: it fills only if the price comes up to the trigger and at
  most to the limit, never chased (spec 021).
- **Results inside the hold:** `trade.py:results_in`, NSE's `event-calendar?index=equities`, a "result" purpose
  between today and the exit date. In the brief it is not checked (`results={"checked": False}`); `trade.py plan`
  checks it per ticket. The risk gate **blocks** it in novice mode (on), else warns (`check.py:check_swing`).
- **Bans:** `surveillance:verdict` blocks NSE's ASM and GSM lists, the trade-for-trade series (BE, BZ), a 2 % or
  5 % price band, and a promoter pledge over the limit (`PLEDGE_MAX`, a lower one in novice mode); a 10 % band
  warns; a list NSE did not serve is "not checked", never clean. On paper the risk gate turns these blocks into
  warnings (`check.py:surveillance_rule`), but `swing_picks` drops a blocked row before it reaches a recommendation.
  Ex-dates of splits, bonuses, demergers, rights, consolidations or schemes, and a dividend of 2 % of the price or
  more, inside the hold (`trade.py:ex_events`, NSE's `corporates-corporateActions`): blocked in novice mode, else
  warned (Zerodha cancels a GTT before such an ex-date).

### 3.3 Sizing and caps (item 3)
`swing:size` takes the smallest of these whole-share limits, in this order (the first that equals the minimum is the
"decider"):
1. **max loss:** `swing:max_qty_for_loss(entry, stop, 500)`: the most shares whose `qty x (entry - stop)` plus a
   delivery round trip at the stop fits Rs 500 (it starts from `500 // risk` and steps down);
2. **position cap:** `25,000 x 50 % // entry`;
3. **max order:** `50,000 // entry`;
4. **cash:** the book's cash, buy costs included; **left out on paper** (`nse:paper_swing_uncapped`, spec 077);
5. **gap cap:** `2 x 500 / max(the stock's 1st-percentile opening gap down over 250 sessions, 12.5 %) // entry`
   (`swing:gap_p1`, `STRESS_GAP`).
- Zero shares raises an error (no order); the row is then "no size fits" and is turned down. It is never booked.
- **Minimum order:** the value `qty x entry` under `max(config min_order_inr 1,000, swing min_order_inr 3,500)` is
  refused (spec 065).
- **Ticks:** entry (trigger and limit) rounded up by `nse.tick_up`; the stop one tick under the 10-session low,
  rounded down (`swing:stop_for`, `nse.tick_down`). `nse.tick_size` holds NSE's price-band ticks.
- **`paper_no_cap`'s exact effect** (`nse:paper_swing_uncapped`, true only when `paper` is exactly true and the switch
  is on): it removes the slot count (`max_open`) in the evening and the gate, the open-risk cap, the cash limit in
  sizing and the gate's cash check (the book's cash may go below zero, "notional"), and the swing share of the
  combined budget. The Rs 500 max loss, position cap, max order, gap cap, minimum order, stop distance, reward:risk,
  setup and surveillance rules all stay.

### 3.4 Risk checks (item 4)
`nse-risk/check.py:check_swing`, for a swing BUY:
- format (a stop-limit entry is an SL order with trigger at or under the limit);
- the blocked list; a stop that exists and sits below the entry;
- loss at the stop plus delivery costs at most `swing.max_loss_per_trade_inr` (500);
- stop distance at most `max_stop_pct` (15 %), and at least `min_stop_atr` x the plan's ATR (no ATR: blocked);
- the gap cap; reward:risk at least `min_reward_risk`;
- open risk plus this loss at most `max_open_risk_inr` (**skipped** by `paper_no_cap`);
- value at least the minimum order (3,500) and at most `max_order_inr`; at most 50 % of the swing capital;
- cash (**skipped** by `paper_no_cap`);
- no open position or resting entry for the stock (no adding);
- open or resting count under `max_open` (**skipped** by `paper_no_cap`);
- for an evening entry, its fill day is the next trading day; in the session, the window 09:30 to 15:15;
- the plan is today's; no duplicate BUY in the batch;
- a daily order cap (`nse:day_caps`, off on paper with `paper_no_trade_cap`);
- the next session's band from Kite's quote (a trigger or limit above tomorrow's upper circuit is blocked);
- results and ex-dates inside the hold (block in novice mode); the user's approved lessons (`lessons:blocks_for`).
- **Day's risk for swing:** there is no swing-only daily loss limit. Open swing risk is
  `swing:open_risk` (sum of `max_loss` of open positions), capped by `max_open_risk_inr` on live, and the combined
  budget (`check.py:combined_rule`, spec 014) leaves the paper swing book out.
- **Where a verdict is recorded:** `trader/state/risk.json`, `verdicts` keyed by the order's fingerprint
  (`nse.fingerprint`), with `verdict` PASS or BLOCK and the reasons (read back by `agent.py:ticket_outcomes`).
- **A BLOCK** is printed in the gate's report and the ticket list; a BLOCKED ticket is never offered for a yes and the
  standing paper yes leaves it alone (`ticket.py:cmd_standing_paper`).
- **Exits:** a SELL of a swing position is never blocked but for format and shorts (it must sell the whole position,
  `check_swing`'s first branch), so the day limits never stop an exit.

### 3.5 The research registry (item 5)
`trader/research/registry.json`, read in place: 86 entries (58 hypotheses, 28 results). **Its hash chain holds**
(re-computed with `nse-scanner/prereg.py:_hash`'s formula, `sha256(prev + json.dumps(entry without hash,
sort_keys, compact separators))`, from "genesis", each `n` in order). Outcomes: 14 FAIL, 5 INCONCLUSIVE, 1 PASS, 38
open. **The one PASS is an intraday rule** (an opening-range breakout filter). **No swing pick rule has a PASS.**
Swing-related entries:
- closed (no edge): a 52-week-high breakout, a Nifty-dip rule, the quality-momentum breakout (all FAIL); the
  quality-momentum EP variant and its trailing-stop control (INCONCLUSIVE); two NR7 breakout rules (FAIL);
- open forward tests, each judged after 30 graded weeks or signal dates, families in brackets: every evening
  candidate graded virtually (breakout; about mid June 2027; the one the paper book feeds, section 3.6); EP catalyst
  breakouts (event; 2027 at the earliest); SUE and residual-momentum swing candidates on paper (fundamental and
  other; late and mid 2027); the swing exit shadow (other; mid 2027); new-listing drift (event; late 2027); rank IC
  and residual momentum (other; June 2027); SUE and earnings-surprise variants (fundamental; mid 2028).
- Tries recorded before the latest entries: 22 to 25 (`tries_before`), the count the deflated-Sharpe hurdle uses.
- Entry numbers and test ids stay on the PC, as the proposal asks. The copy into V2's `runtime/v1/research/` waits
  for V1's idle window (after the evening `day_done`).

### 3.6 Virtual grading of every evening candidate (item 6)
`_lib/swingstreams.py`, source `evening` (spec 077), file `trader/swing/streams.json`, `entries[]` of
`{source, symbol, signal_date, stop, grade, ...context}`:
- `swingstreams:evening_signals`: every row of that evening's swing brief (sized, unsized and skipped).
- `swingstreams:record` adds them deduplicated by (source, symbol, day) and grades open ones each evening;
  `attach_context` adds the brief's raw odds and context (spec 086 and 087).
- `swingstreams:stop_of`: one tick under the 10-session low through the signal day.
- `swingstreams:grade_entry` (the fill model): entry at the next session's **open**; no trade when that open is at
  or under the stop or the stop is wider than 15 %; then `catradar:grade` with the same 2R target and 10-session exit
  at the 10th session's close, an open through a side filling at the open, delivery costs at the Rs 500 size
  (`catradar:cost_R`); a split or bonus inside the hold is left out (`catradar:jumped`).
- The judging rule (`swingstreams:weekly_report`): the mean net R of each ISO week's graded candidates (signal week),
  Newey-West over 2 weeks, through `evaluate:hurdle`; a pass is mean above 0 and t at least 3 over at least 30 weeks,
  with the deflated Sharpe at least 0.95.
- It differs from the paper book on purpose: the book enters by a stop-limit that can lapse, the record at the open.
- The one-week fixture waits for V1's idle window (step 11, item 6).

### 3.7 V1's forward-test file (item 7)
Waits for the user's export from V1, under V1's copy rules.

### 3.8 The news step (item 8)
- When: `agent.py:swing_tickets` runs `news --symbols <SYM> --hours 72 --max 4` for each planned symbol, after the
  plan and before the risk gate, and prints it for the user.
- Sources (`nse-news/news.py`): NSE's own filings first (`news:nse_filings`, `corporate-announcements?index=equities
  &symbol=`; the market-wide dated list `news:market_filings`, capped at 500 rows); headlines from Google News India
  RSS, Business Standard's RSS feeds and Zerodha's Pulse (`news:market_feeds`); NSE's F&O ban list.
- Word lists: `news:TAGS`, `TONE_ADVERSE`, `TONE_POSITIVE`, `TONE_BOILER`, `ROUTINE_FILING` (word-boundary regexes,
  V1 rules 28 and 29); `news:tone_of` gives a stock's tone from its items.
- **What a filing does to a swing candidate: nothing automatic.** The risk gate never reads news (`check.py` has no
  news check). A filing's tone is used for the EP catalyst practice (`catradar`), and `news:results_filed_today` feeds
  the intraday results veto.
- Whether NSE's site refuses an honest client: V1 reads it through `nse.NSESession` daily. No refusal is recorded in
  the code paths read here. Not re-tested today (no V1 code was run).
- The 20 or more trading days of filings' text wait for V1's idle window (a cut fixture).

### 3.9 Bars and corporate actions (item 9)
- **Daily bars for the scan's levels** (`dailydata:load`, spec 028): Kite's daily cache
  (`trader/research/bars1d_kite`), with NSE's own bhavcopy (`sec_bhavdata_full`, `trader/data/bhav/`) laid over the
  latest 3 sessions (`WINDOW`); after 15:30 and before NSE's file, Kite's quote for today's close (spec 022); then
  screener.in's chart for a few missing stocks; Yahoo as the last resort, flagged.
- **Adjustment:** Kite's history is used as served. NSE's previous close is checked against the cached bar
  (`PREV_TOL` 0.05 %); a cached close up to 10 % under it with an ex-date is taken as a dividend adjustment
  (`DIV_MAX`); a real mismatch (a split or bonus) re-reads 30 days of Kite's history (`HEAL_DAYS`), and a stock still
  mismatched is named (`MISMATCHED`). The replay drops sessions with an open over 25 % from the previous close.
- **5-minute bars for fills and exits** (`trade.py:settle_resting` and `cmd_manage`): `nse:fetch_chart(...,
  interval "5m")`, which is **Kite's history when Kite is up** (retried once, then an error: no Yahoo), else Yahoo.
  `nse.intraday_bars` keeps the session's bars. A resting entry whose bars cannot be read stays resting; a position's
  levels are "not checked this run".
- **Splits, bonuses and results dates:** NSE's `corporates-corporateActions` (`trade.py:ex_events`) and NSE's
  `event-calendar` (`trade.py:results_in`).
- The three bar cuts for the swing-book fixture's trades wait for V1's idle window.

### 3.10 The stock list (item 10)
- `trader/universe.txt`: the Nifty 500 from niftyindices.com (the file's header: "2026-11-27 08:00 IST"; 495
  stocks), written by `scan.py universe`. `trader/equity.txt` (every EQ stock) and `trader/new_listings.txt` (EQ
  stocks listed in the last 180 days and not in the universe) come from NSE's `EQUITY_L.csv`, re-read when over 20
  hours old (`scan.py:write_listings`).
- The swing scan reads `universe:scan_keys` = the Nifty 500 plus the new listings (734 asked on 27 Nov).
- `universe:listed_after(day)`: {symbol: listing date} for new listings dated after `day`, from NSE's own listing
  file. A stock with no NSE bar possible yet is never treated as a gap for another source (V1's fix of 25 Nov).
- **Recorded each evening?** Yes: `trader/swing/watchlist.json` keeps `requested` and `asked` (the stocks asked
  for), plus `scanned`, `illiquid`, `failed`, `no_trade`, `reasons`, `covered` and `hits`.

### 3.11 The investor profile's role (item 11)
Field names only (`trader/profile.json`): `age`, `updated`, `emergency_months`, `costly_debt`, `insured`,
`horizon_years`, `max_fall_pct`, `experience_years`, `investable_inr`, `equity_funds_inr`, `monthly_sip`, `goal`,
`coin_equity_inr`, `coin_read`, `cas_equity_inr` (the code also knows `dependents` and `income_stable`, optional).
- `investor:assess` (spec 008, 6.1): **no stock picks of any horizon** while a required field is missing
  (`emergency_months`, `costly_debt`, `horizon_years`, `max_fall_pct`), the emergency fund is under the setting, or
  `costly_debt` is true. Long-term picks also need `horizon_years` at least `min_horizon_years`. The risk level
  comes from `max_fall_pct` (tolerance) and `investor:capacity` (age, horizon, emergency fund, insurance, dependents,
  income, experience), the lower of the two.
- `picks.py:suitability` runs it first in every `picks.py run`, the swing evening included.
- `investor:equity_room` (`investable_inr`, `equity_funds_inr`) and `check.py:live_ceiling` bound a **live** swing or
  long-term entry; paper and practice are exempt. `investor:holding_rules` bounds a long-term buy.

### 3.12 The lasting paper yes (item 12)
`trader/standing_paper_yes.json`, written only by `nse-broker/ticket.py:cmd_standing` with the user's own words
(`--reply`):
- `--always` writes `{always: true, date, words, recorded, spec: "060"}`: every day until revoked;
- without it, `{date, words, recorded, spec: "029"}`: today only;
- `--revoke` writes `{date: null, words: null, revoked, revoke_words, spec: "060"}`.
Readers (all refuse a live config): `ticket.py:standing_words`, `agent.py:paper_standing`,
`nse-trader/runday.py:standing_today`. It covers **paper intraday entries** (`cmd_approve --standing` and the
scheduled fast path, spec 046) and **paper swing stop-limit entries** (`ticket.py:cmd_standing_paper`, spec 060),
each only after the risk gate PASSED it. Without it the evening stops at the tickets: "Claude asks about ONE order at
a time". The user's words are not copied here.

### 3.13 The pick record (item 13)
`trader/track.json` (`_lib/track.py`), a hash chain:
- `nse-picks/picks.py:cmd_run` appends each **printed pick**, which means recommendations only. Practice never enters
  it (`practice_swing_all` is in `agent.py`, outside `picks.py`).
- Both horizons are possible (a swing record keeps entry, stop, target, hold, exit date, `p_win`, `exp_R_low`).
  Today it holds 20 entries: 13 long-term picks and 7 corrections, **no swing pick** (none passed).
- Grading:
  - `track:grade_long`: the fill is the pick session's close or the next open (`track:fill`), costed at the user's
    real lot size (`track:lot_inr`), after delivery costs and tax.
  - `track:grade_swing`: the plan replayed on daily bars.
- The benchmark: AMFI's daily `NAVAll.txt`, the **Flexi Cap direct growth** schemes, snapshotted on the days V1 runs
  (`track:snapshot`). The median and top quarter of the schemes in both snapshots (`track:fund_returns`,
  `fund_over`). The Nifty 50 is NIFTYBEES (dividends reinvested).
- The headline is a time-weighted NAV of equal-weight sleeves, one per recording day, the same sleeves for the fund
  and the Nifty (`track:sleeve_values`, `nav`), with XIRR beside it (`track:money_weighted`).
- The bar (`track:bar_status`): return at least the median fund's plus 25 % of it, and no deeper fall. TOO EARLY
  under 12 months or 20 graded picks; MET after 3 years and 30 graded picks with the one-sided 90 % bound above 0.

### 3.14 Slippage and refused fills (item 14)
**No slippage** is added to a paper swing fill or exit:
- `swing:stop_limit_fill` fills at the open (when triggered at the open, at or under the limit), at the trigger, or
  at the limit;
- `swing:check_position` with `swing:step` fills a stop or target at its level, or at the open on a gap.
**No fill is refused** for a circuit or thin volume: neither function reads volume or bands. Circuits are handled
only before the order, at the gate, and an evening entry also by its stop-limit:
- a trigger or limit above tomorrow's upper circuit (Kite's quote) is blocked;
- a stock that closed locked at a circuit gets a warning;
- a 2 % or 5 % band blocks on live and warns on paper.

## 4. What waits on the PC (and why)
- Step 10(b), V1's evening book copy: from your task M.3 on, made after V1's `day_done` (or before 08:00).
- The parts of step 11 that need copies or fixtures, made in V1's idle window and sent as cut fixtures in a later
  note:
  - item 5's registry copy (it stays on the PC; only the note above travels);
  - item 6's week of evening grades;
  - item 8's 20+ days of filings' text;
  - item 9's three bar cuts.
- Item 7: the user's export.
- Step 4's expired-token card (a trading morning before V1's login). Step 6 stays held.
