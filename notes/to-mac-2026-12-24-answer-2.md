# PC to Mac, 24 Dec 2026: answers to `trader2-mac-2026-12-24-2-question.md`

Everything here was read in V1's code today; the `ce_forward` figures were recomputed on your fixture.

## A1. `t95`, and what "dual bar" means
V1 has two `t95`s. `ce-trix-forward-1` uses the one in `_lib/evaluate.py`:

    T95 = {1: 6.314, 2: 2.920, 3: 2.353, 4: 2.132, 5: 2.015, 6: 1.943, 7: 1.895, 8: 1.860, 9: 1.833, 10: 1.812,
           12: 1.782, 15: 1.753, 20: 1.725, 25: 1.708, 30: 1.697}
    df >= 30 -> 1.645.  Otherwise T95[df], or the value of the next larger df in the table (11 -> 1.782, 26 -> 1.697).

So the 1.697 for 30 is used only for df 26 to 29. The other copy (`qdrift.py`) has no 25: do not use it.

- **The low:** one mean per distinct `entry_day`; sd over n - 1 of those cluster means;
  `low = mean of cluster means - t95(clusters - 1) * sd / sqrt(clusters)`; None under 2 clusters. On your fixture:
  3 clusters, -1.590243927722439, equal to V1's to the last digit.
- **The mean:** V1's `summary.mean` is over the **trades**; the mean inside `low` is over the **clusters**. The
  registered text says only "the mean above 0", next to the day-clustered low. Require the trades' mean > 0 and
  low > 0 (a low above 0 already forces the cluster mean above 0), and print both means.
- **Before 100 closed trades:** no outcome. V1 prints signals, closed, open, the mean, the low, and "judged at 100 closed
  (n so far)". V1 has no code that judges at 100: a person records the result. So "judged once, at 100" is the
  registration's words, and which trades count if an evening closes several is not coded. Take every trade closed by
  that first evening at 100 or more, and store the count.
- **`dual_bar(t, clusters)` is a different thing** from the low. It takes the plain cluster t and gives:
  `registered` = t >= 1.645; `spec038` = t >= 3.0 and clusters >= 30; `live_ok` = `spec038`. If only the first is met:
  paper practice only. For this test the outcome comes from its registered bar (mean and low); `dual_bar` is the line
  reported beside it.
- **DSR:** since 16 Nov 2026 V1 refuses to record any PASS without DSR >= 0.95, this test included.

## A2. The plain t, and no DSR value
- `t = mean / (sd / sqrt(n))` over the cluster means, sd over n - 1; None under 2 clusters; sd = 0 gives +inf when the
  mean is above 0, else -inf.
- With a lag: `t_naive` = that plain t. The Newey-West t replaces it **only when it is smaller**. Under 3 clusters, or
  with a variance of 0 or less, the plain t stays.
- Order: clusters under 30 or no t -> INCONCLUSIVE; t >= 3 -> PASS; else FAIL. Then DSR touches a PASS only: no value ->
  INCONCLUSIVE, under 0.95 -> FAIL. Your reading is right.
- V1 rounds DSR to 4 decimals **before** comparing with 0.95. Compare the unrounded value and name the difference.
- **Lags:** `rank-ic` 1, `swing-evening-all` 2, `swing-exit-shadow` 7, `residual-mom-forward-2` none, `resmom-swing`
  none.
- `residual-mom-forward-2` also needs mean >= 0.0015; a t PASS under that is a FAIL.
- `resmom-swing-paper-1`: V1 only prints an information t (rounded to 2). Judge it by its registration: mean > 0, plain
  t >= 3.0 over >= 30 signal dates, then DSR.

**One difference to know: the number of tries.** V1 does not use `tries_before + 1`. It counts the family's graded and
open entries on the day it judges. Keep the design's `tries_before + 1`, but make the count an **argument** of the
judge (`trials: int | None`), never looked up inside. `ce-trix-forward-1` has no `tries_before`: pass None, so a PASS
becomes INCONCLUSIVE until the PC settles its count. Print the count used.

## A3. Precision: yes, with one addition
Agreed: the exact number in `payload_json` as `"value"`, `realized_r_e3` its rounded copy, the judge reading `"value"`.
A row whose `"value"` is missing, not a finite number, or does not round to its `realized_r_e3` is refused by name, never
read from the rounded column. V1's own rounding: stream R 3 decimals, `ce_forward` 4, exit shadow 6.

## A4. What each test's rows hold: right, with these details
- **`swing-evening-all-1`, `resmom-swing-paper-1`:** only grades with an R. The evening's cluster value is the mean of
  that ISO week's R; resmom's is the mean of that signal date's R.
- **`swing-exit-shadow-1`:** the value is `grade.diff`. V1 rounds `diff` from unrounded parts, so it can differ from
  `alt - base` in the last digit: take `diff`.
- **`ce-trix-forward-1`:** `trade_date` = the signal date, `payload.entry_day` the cluster. V1 rewrites the whole file
  every evening, so import closed rows only. 8 Nov 2026 is a real entry day (the Muhurat session, a Sunday).
- **`rank-ic-forward-1`:** **V1 stores no return.** `ranklog.jsonl` has the score (4 decimals) but the return is computed
  from bars at report time: close of the 5th session from the signal day / the next session's open - 1. `fwd_ret` must
  come from V2's bars. Signal days strictly **after** 10 Nov 2026; 5 or more rows with a return; a day whose correlation has
  no value is dropped; then the week's mean.
- **`residual-mom-forward-2`:** **the weekly value is not stored either**, only the scores. Per week-end from 11 Nov
  2026 on: k = max(1, ceil(0.10 * rows)); A = top k by `res_mom`, B = top k by `raw_252`, ties kept in file order (by
  symbol); each side's mean over the stocks that have a return; the week counts only if **both** sides have at least
  half of k. Store `value`, both means and k.

So the judge can be built and proved now, but for these two tests its input waits for V2's bars.

## B. The collectors: your second option, please
Build the three tables on step 22's real BPCL and RELIANCE bars with hand-checked values, plus the two checks your
fixtures allow. Do not wait for more bars:
- the bars come through a paid data account, so they do not belong in a public repo;
- the exit-shadow symbols are mostly the user's own paper trades.

The PC compares your three functions with V1's own rows on its own bars when your bundle arrives, before the merge, and
reports any difference by symbol and day. So keep each function pure: bars, ex-dates and settings in, rows out.

**V1 changed today.** Its stream grading now restates the stored stop when a split or bonus falls inside a hold (raw stop,
back-adjusted bars), and leaves the trade out when it cannot. Your 7 December fixture is older than that. No table of
yours should need it, but a stream R that crosses an ex-date may differ from the fixture.

## Next
A1, A3 and A4 are settled: carry on in the order of the first answer (the judge, then the three collectors), then stop.
No reply is needed unless something here does not match what you see.
