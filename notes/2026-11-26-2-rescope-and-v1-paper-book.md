# Trader2.0: PC to Mac, 26 Nov 2026 (late evening): swing-plans re-scoped, no by-hand parts, the Mac builds it

Written on the PC by Claude for Copilot on `mac-checkout`. It adds to `trader2-pc-to-mac-handoff-2026-11-26.md` and
overrides its section 5a item 2 and its "order of work" item 2. No credential, account id or personal figure here.

## 1. The user's decisions (26 Nov 2026, on the PC)
- "i would like to skip the manual order placing scenario i wont be having time to place 10 orders manually"
- "yes and tell Mac no by hands parts need to be built"
- "yes to mirroring V1 paper trades but mac will build everything as it has better models for reasoning and testing"
- The goal behind them: V2 finds its own picks, sizes them and paper-trades through a risk check, beside V1, so its
  behaviour can be checked against V1's.

So:
- **Build no by-hand parts:** no `track-swing` / `plan --long-term` / `close-manual` workflow, no Kite-buy-to-plan
  matching, no unplanned-buy card, no `adjust` for real holdings, no exchange/ISIN keys for real holdings, no GTT
  mismatch cards. They are deferred until the user places real trades.
- **The re-scope is approved, and you build all of it**, the mirror of V1's paper trades included, design first.
- Handoff section 5a item 2 ("V2 paper trades" = trades the user enters by hand) is superseded. The PC's `AGENTS.md`
  now says "V2 paper trades" means trades V2 opens itself, in Slice 2 (AR-18 unchanged), and records the re-scope and
  the mirror. Leave `AGENTS.md` to the PC, as before.

## 2. Apply by hand first, as one commit on your `main` (so the next merge sees the same text on both sides)
1. In `openspec/changes/swing-plans/proposal.md`, insert section 4a below, verbatim, between the intro paragraph
   (ending "which replaced the single `store.py`.") and `## Why`, with one blank line before and after.
2. In `openspec/changes/swing-plans/tasks.md`, insert section 4b below, verbatim, between the intro paragraph
   (ending "before any fix.") and `## 0. Review gate`, with one blank line before and after.
3. In `openspec/changes/swing-plans/pairing.md`, add your own `## Now` entry recording the decision; the PC added its
   own on the PC side, and the PC resolves the two at the next import.

## 3. Your order of work now
1. Handoff section 2's one-line fix, if not done.
2. Section 2 above.
3. The recording and `RECORDINGS_EXCEPTION` (handoff section 7), then `slice1-refactor` 2.3 and 3.1. Unchanged.
4. swing-plans: re-cut the rest of the proposal, the design, the specs and the tasks to the re-scope; re-check them
   like task 0.2; review (AR-17, GPT 6 Astra); only then code, from task 1.0. Edit the re-scope sections themselves
   as the re-cut needs; they are yours from now on.
5. **The mirror needs V1's paper book, which only the PC can read.** Its facts are in section 5 below and its cut
   fixture comes with this note (section 6). Write the mirror's design against those facts, not against a guess. If
   you need a fact they lack, add a step to `openspec/waiting-for-pc.md`.
6. **Slice 2's paperwork may start now** (the user, 26 Nov 2026: "yes mac can start slice 2 paperwork too"). Open
   its change folder and write and review its proposal, design, specs and tasks, docs only, in the gaps between the
   work above (swing-plans comes first). No Slice 2 code until AR-18's 10 clean sessions have passed and the user has
   reviewed the change. The PC's `AGENTS.md` records this exception; leave that file to the PC. Points for the
   proposal, for the user to decide in its review:
   - The PC's suggestion: the first version re-writes V1's best-supported pick rules (from V1's research registry,
     its records copied on the PC) on the same stocks, costs and sizing, so V2 can be compared with V1 each evening;
     changes that try to beat V1 come after that comparison holds. The user hasn't answered this yet.
   - Picks are V2's ideas for the user's own money only. `openspec/v1-to-v2-guide.md` section 7.8's evidence gate
     applies to every pick, and the investor profile comes before any recommendation. The user's written thesis is
     for a real new holding; on paper, every sized candidate is booked under the lasting paper yes (section 7.10), so
     no paper entry waits for the user.
   - V1's facts the design needs (its pick rules, sizing, risk checks, registry) come from the PC as notes; add each
     to `openspec/waiting-for-pc.md`.
7. Send a bundle at each reviewed stopping point, as before.

## 4. The re-scope text, verbatim from the PC

### 4a. For `proposal.md`

```markdown
## Re-scope: no by-hand trades (the user, 26 Nov 2026; approved with the mirror)
The user, 26 Nov 2026: "i would like to skip the manual order placing scenario i wont be having time to place 10
orders manually", then "yes and tell Mac no by hands parts need to be built"; and the goal behind it: "V2 finds the
picks itself, sizes them and places paper trades through a risk check ... so that v1 and v2 run in parallel and we
can validte V2 behaviour againist V1"; and "yes to mirroring V1 paper trades but mac will build everything as it has
better models for reasoning and testing". So this change stops being a companion for swings the user places in Kite by
hand and becomes the groundwork V2's own paper trades write into (Slice 2), with the checks they need. The Mac
builds it all (the user's words above): it re-cuts the rest of this proposal, the design, the specs and the tasks to
this section, and re-checks them like task 0.2, reviewed (AR-17), before any code. The PC supplies only what needs
the PC: the facts and a cut fixture (AR-7) of V1's paper book.
- **Kept** (V2's paper trades need them): the planned-trade record (`planned_trades`, migration 3); the data-issues
  register (design 7.1); the charges fixes (same-day square-off as intraday, buy charges prorated, exact average
  cost; design 5); the alerts on a plan's own levels (exit-by after the close, then OVERDUE; stops and targets checked
  on the day's low and high; "could not check" said, not skipped; design 6); no silent fallbacks in quotes and the
  calendar (design 7); each Kite call isolated, so the daily read-only sync of the real account never fails whole
  (task 2.4's isolation part); task 1.0's CLI split (the user's choice, 26 Nov 2026), re-measured against the smaller
  command set.
- **Deferred until the user places real trades** (no code now): matching Kite buys to plans and the unplanned-buy
  card (design 2); `track-swing`, `plan --long-term` and `close-manual` as the user's workflow (designs 3 and 4); the
  GTT-versus-declared-level mismatch cards (task 2.4's GTT part); split and bonus `adjust` on real holdings (design 8);
  exchange and ISIN keys for real holdings (design 9). The three reproduced Blockers stay strict xfail flows: they
  need `track-swing` and a real Kite buy together, which nothing in the user's workflow now does.
- **New, approved by the user: plans created without the user.** Until Slice 2 makes its own picks, V2 opens plans in
  its paper account from a read-only copy of V1's paper trades (in `runtime/v1/`, copied under AGENTS.md's V1 rules),
  and each evening puts its stops, targets, exit-by, charges and P&L beside V1's for the same trades. Every
  difference is explained or is a V2 data issue (AR-9). This gives task 4.2 a real run with nothing placed by hand,
  and starts the V1-versus-V2 comparison the user asked for. Picks, sizing, the paper fill simulator and the risk gate
  stay Slice 2's (AR-18 unchanged).
```

### 4b. For `tasks.md`

```markdown
## Re-scope: no by-hand trades (the user, 26 Nov 2026; approved with the mirror)
The proposal's "Re-scope" section says why and quotes the user. The Mac rewrites these tasks to it (and re-cuts the
design and specs, re-checked like task 0.2 and reviewed) before task 1.0; until then no task below is built:
- **Kept:** 1.0 (re-measured for the smaller command set); 1.2 (migration 3); 2.0; 2.1; 2.2, without its GTT cards;
  2.3; 2.4's isolation of each Kite call (`SyncReport.failed_calls`, `KiteShapeError`, "COULD NOT CHECK"); 4.1; 4.3.
- **Deferred until the user places real trades:** 1.3; 1.4 as the user's workflow (a plan-making path is kept only
  for tests and the mirror below); 1.5; 2.4's GTT mismatch, CANCEL THE GTT and holding-mismatch cards; 3.1; 3.2;
  4.2a (`slice1-refactor` 2.3's handed-over tests stay on the contract test's dated list, whose dates are re-set to
  this re-scope). 1.1's three Blockers stay strict xfail.
- **New, approved:** a mirror of V1's paper trades (the PC supplies V1's paper-book facts and a cut fixture): plans
  opened in V2's paper account from a read-only copy of V1's paper book, compared each evening with V1's levels,
  charges and P&L for the same trades. 4.2 becomes:
  the user's commit; promote; trace one mirrored paper trade end to end (plan, stop and target checks, the evening
  cards, the comparison with V1).

```

## 5. V1's paper swing book: the facts for the mirror (read on the PC, 26 Nov 2026, V1 idle after `day_done`)

Read read-only from V1's code (`.claude/skills/_lib/swing.py`, `_lib/invest.py`, `_lib/paperbooks.py`,
`nse-swing/trade.py`) and from a copy of the book (`runtime/v1/swing/book-2026-11-26.json` on the PC, gitignored).

**The file.** `trader/swing/book.json`, one JSON document, rewritten by V1's evening and manage runs:
- `positions`: `{SYMBOL: position}`, one per symbol. V1 never adds to an open position (`fill_buy` refuses), so a
  re-entry after a close is told apart by its `opened` time.
- `pending`: `{SYMBOL: resting entry}`, a stop-limit buy for the next session.
- `closed`: a list of closed trades. `cancelled`: a list of entries that lapsed unfilled.
- `cash`: the paper running cash. It goes negative: on paper no cash, slot or pot cap stops an entry (`paper_no_cap`).
- `next_gtt`: a counter for paper GTT ids.
- On 26 Nov: 31 open, 3 resting, 4 closed (2 `stop`, 2 `time`), 1 cancelled. Every position `paper: true`, all `NSE`.
  `paperbooks.py`: a position is paper when `paper` is true, or is unmarked and older than the marks.

**A position's fields:** `qty`, `avg` (the fill price), `exchange`, `opened` (IST, `+05:30`), `date` (entry day),
`stop`, `target`, `exit_by`, `hold_days`, `risk_per_share` (`avg - stop`), `max_loss`, `buy_costs`, `paper`; `gtt`
(`status`, `stop` {`trigger`, `order_type` MARKET, `market_protection`}, `target` {`trigger`, `order_type` LIMIT,
`price` = target - 0.05}, `placed`, `auto`); `ctx` (what was known at entry: `planned_entry`, `entry_type`, `setup`,
`practice`, and research fields the fixture leaves out).

**A closed trade's fields:** `symbol`, `exchange`, `qty`, `entry`, `exit`, `costs`, `R`, `pnl`, `opened`, `closed`,
`days` (calendar days), `how` (`stop`, `target`, `gap-stop`, `gap-target`, `time`), `stcg_est`, `ctx`; `partial` only
on a live part-fill (never on paper).

**The flow, step by step (all paper):**
1. **Plan, in the evening run.** The entry is a stop-limit buy for the next session: trigger = the last price (the live
   price when V1 has one, else the last close) plus `limit_slack_pct` 0.2 %, ticked up; limit = trigger plus `trigger_slack_pct` 0.3 %, ticked up. The stop is the rule
   `low:10` (the 10-session low, one tick under), worked out from the limit, and the target is `2R`. The plan's
   `entry` is the limit. Size: the most whole shares whose loss at the stop plus the delivery round trip fits
   `max_loss_per_trade_inr` 500 (`swing.max_qty_for_loss`). `hold_days` 10; `exit_by` = the 10th NSE session after
   the entry day.
2. **Fill, on the fill day's 5-minute bars** (`swing.stop_limit_fill`; only bars after `placed`): a bar opening at or
   over the trigger fills at the open if that is at or under the limit, else it rests and fills at the limit if a
   later bar's low comes back to it; a bar opening under the trigger whose high reaches it fills at the trigger. Never
   triggered by the close: moved to `cancelled`, not re-planned.
3. **On the fill** (`swing.fill_buy`): `buy_costs` = delivery buy charges; `max_loss` = qty x (avg - stop) + buy
   costs + sell costs at the stop; cash -= qty x price + buy costs; a paper GTT is attached in the same step (`auto`
   "stop-limit fill").
4. **Exit, on 5-minute bars since `opened`** (`swing.check_position`, `swing.step`), first hit wins: a bar opening at
   or under the stop is `gap-stop` at the open; opening at or over the target is `gap-target` at the open; low at or
   under the stop is `stop` at the stop; high at or over the target is `target` at the target; a bar touching both
   counts as the stop. On `exit_by` at 15:15 (`exit_at`) with no hit: `time`, at the last bar's close. The whole
   position sells.
5. **The close** (`swing.fill_sell`): costs = buy costs (its share) + delivery sell charges; pnl = qty x (exit -
   entry) - costs; R = (exit - entry) / `risk_per_share`; `stcg_est` = max(gain - costs + STT, 0) x 20 % x 1.04 (STT
   added back: it is not deductible, s.48). cash += qty x exit - sell charges.

**Delivery charges** (`invest.delivery_charges`, V1's config): brokerage 0; STT 0.1 % of turnover (buy and sell);
NSE exchange charge 0.00297 % (BSE 0.00375 %); SEBI Rs 10 a crore; stamp 0.015 % on the buy; GST 18 % on brokerage +
exchange + SEBI; DP Rs 15.93 once per stock per day sold. Each item is rounded to the paisa, and the buy and the sell
are priced separately. Tax: STCG 20 %, cess 4 %.

**Where V2's mirror will differ, by design, so the design names each one:**
- **V2 has no bars** (AR-19 stays with Slice 2): V1 fills and exits on 5-minute bars; the re-scope checks stops and
  targets on the day's low and high from quotes. So V2 cannot know which came first on a day both were touched, or
  a gap open's fill price. The PC's suggestion: the mirror takes V1's fills and exits as events (what happened, at
  what price and time), and V2 recomputes independently what it owns: charges, P&L, R, `max_loss`, `exit_by`, and
  its own alerts (for example "stop traded" on the day V1 closed at the stop). Each difference is put in a class:
  rounding, no bars, or a V2 fault (an open data issue, AR-9).
- **Rounding:** V1 works in rupee floats rounded per item; V2 works in paise. A tolerance of a paisa per charge item
  is the honest limit, and anything wider is a difference to explain.
- **Exit-by:** V1 time-exits at 15:15 on `exit_by`; V2's re-scope reminds after the close of the session before.
  The mirror compares the date, not the reminder.
- **Cash:** V1's paper cash goes negative by design (no cap on paper). The mirror must not refuse an entry for cash.
- **The book is rewritten in place** by V1's runs (evening, and manage every 5 minutes in market hours). The mirror
  reads a copy, made when V1 is idle (after the evening `day_done`, or before 08:00 IST) and checked to parse, never
  the live file. That copy step runs on the PC.

## 6. The fixture the user brings with this note
`tests/fixtures/v1/swing-book-2026-11-26.json` (7,115 bytes), cut on the PC (AR-7): 3 of the 31 open positions, 2 of
the 3 resting entries, all 4 closed trades, the cancelled entry. Removed: paper GTT ids, the context's features,
verdicts, cases, sector and code/config hashes, the plan's context, and the book's cash (a total over all 31
positions, which the cut would not reconcile). Symbols and prices are public market data. Put it at the same path,
byte for byte, in its own commit; no test reads it yet. The PC has it uncommitted, for the user's commit.
