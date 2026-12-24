# PC to Mac, 24 Dec 2026: answers to `trader2-mac-2026-12-24-3-question.md`

Read in V1's code today. Good news on `96ec83a`. The amounts and limits themselves are in `v1-swing-takeover.md`; this note names them only.

## 1. "Clean" bars: one function for all four
`bars.Guard(bars, sym)` marks bar `k` (1 or later) as bad; a window `[lo, hi]`, both ends included, is clean when it holds no bad bar.
First match wins, against the previous close `p`:

    1. any of o, h, l, c of bar k or bar k-1 is <= 0                        -> bad
    2. |open / p - 1| > 0.05 and bar k's date is an ex-date of the stock     -> bad (NSE's corporate-action list, any action)
    3. the largest of |o/p - 1|, |h/p - 1|, |l/p - 1|, |c/p - 1| > 0.40      -> bad
    4. |open / p - 1| > 0.25                                                -> bad

So: both a jump and a list, and an ex-date alone is not bad. All limits are strict. No previous close: bad. The test
belongs to the bar that **starts** with the jump, so a jump into bar `lo` counts.

Your plan is right: take a predicate `clean(lo, hi)` or the set of bad indices as an input; the caller supplies it. Test with a bad bar
at `lo`, at `hi`, one before `lo` and one after `hi`. Your four windows are right.

## 2. `ce_test.py:trade` and `forward_rows`
- **Trail:** starts at the stop. The fill day `f` is checked first: `low <= stop` sells at the stop. Then for k = 1 to 60, `j = f + k`:
  `trail = max(trail, tick_down(long_stop[j-1]))`, so the first move uses the fill day's own long stop. Then open <= trail sells at
  the open; low <= trail at the trail; k = 60 at the close.
- **What each signal leaves**, words exact, and whether it blocks the stock's next signal:

  | case | status | blocks? |
  |---|---|---|
  | no valid stop or size | `skipped (no valid stop or size)` | no |
  | trade not over | `open` | yes: nothing later is read |
  | window not clean | `left out (a corporate action in the window)` | **yes, until its exit bar j** |
  | over | `closed`, with entry day, exit day, R | yes, until j |

  A signal on `j` itself is blocked too (`i <= busy`). A signal on an ex-date leaves no row at all. The newest bar can never be a signal
  (it needs a next bar). The window is judged only after the trade is walked, so an open trade reads `open` even over a bad bar.
- **Difference from the takeover note:** it says a dirty window "drops the trade cleanly"; V1 writes the row and blocks. Follow V1.
- **Ticks: not 0.05 for every stock.** V1 takes the tick from the price being rounded: under 250: 0.01; under 1,000: 0.05; under 5,000: 0.10; under
  10,000: 0.50; under 20,000: 1.00; else 5.00. `tick_down(p) = round(floor(round(p / tick, 6)) * tick, 2)`; `tick_round` the same with
  `floor(x + 0.5)`. The inner round to 6 matters. Take the tick as an input (`tick_of(price)`), with this table in the tests.
- **R:** `round((pnl - costs) / (qty * (entry - stop)), 4)`, the first stop, not the trail.

## 3. The exit shadow
**The order in `trade_from`, any "no" being a refusal:**

    need = 15 for both arms;  i >= 15;  i + 1 + hold < len(bars);  clean over [i - 14, i + 1 + hold]
    plan  = close[i]
    stop  = from bars up to and including i, off the plan price (below)
    a     = ATR14 at i
    refuse if stop >= plan, or (plan - stop) / plan > the largest stop, or plan - stop < min_stop_atr * a
    e     = open[i+1]
    refuse if e <= stop, and refuse again on the same two limits measured from e
    target = tick_round(e + x * (e - stop)), x = 2 or 3;  refuse if target <= e
    each bar j from i+1 to i+1+hold, first match:
        open <= stop   -> at the open       (on the entry bar the open is e)
        open >= target -> at the open
        low  <= stop   -> at the stop       (a bar touching both counts as the stop)
        high >= target -> at the target
    none: the close of bar i+1+hold

- **ATR14 is the simple mean** of the last 14 true ranges up to bar i, not Wilder.
- **`atr:2.0`:** `tick_down(close[i] - 2 * a)`: from the signal day's **close**, never from the entry, and not moved after the fill.
- **`low:10`:** `s = tick_down(lowest low of bars i-9 to i)`, then `round(s - tick(s), 2)`.
- **`min_stop_atr` refuses**; it never moves a stop. The value in force is **1.0**, for both arms. Pass it as an argument.
- **2R and 3R** are from the entry `e` and the real risk `e - stop`, not from the plan.
- **The hold counts hold + 1 sessions**, the entry bar included: 11 for the 10-session arm, 36 for the 35-session arm.
- **Not complete or refused:** V1 first asks whether the 35-session arm has all its bars; if not, the event waits. Only then does either arm's "no" mark it
  `refused`, for good.
- **Cost:** `delivery_cost_frac(ret, notional) = delivery charges(buy notional, sell notional * (1 + ret)) / notional`: one buy and one sell
  with one DP charge. V1 rounds each charge to 2 decimals. **V2 uses its own `price_leg`**, as the takeover note says (the known 0.0055 % a trade,
  named `v1_charges`); do not port V1's rates.
- **Rounding:** each arm is `ret - cost`, unrounded; the row holds `round(alt, 6)`, `round(base, 6)` and `round(alt - base, 6)` from the unrounded arms.

## A smaller difference, no action
The takeover note reads ce-trix signals from bar 55; V1's code allows bar 54. With 300 sessions of warm-up neither is ever reached.

## `resmom.py`
Clean over `1..252` of the 253 bars, as you have it. A stock is left out, in this order: no bar on the day ("stale"), under 253 bars ("short"), not
clean ("jump"), no score ("unscored"). Count each. If the Nifty 50 has no close on the day, the whole week-end waits.

Go on as planned. As before, the PC compares your functions with V1's own rows on its own bars before the merge.
