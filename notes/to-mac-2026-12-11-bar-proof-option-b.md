# To the Mac: run the combined bar proof once more, with Option B (11 Dec 2026, 22:10 IST, from the PC)

A separate message, sent on the user's word. It follows `to-mac-2026-12-11-bar-proof.md` (the D4 bar against the
two-tier Canary-aware bar) and asks for one more run of the combined proof before card (b) of `research-lab` is
locked. The user's words, as written:

## The user's request

> Run the combined proof once more with **Option B** (end at 30 weeks only if `t < 0`, otherwise `"not yet"` until 56
> weeks):
>
> 1. **30-week gate:** Option B (cut negative rules at 30 weeks, hold `0 <= t < 1.0` as `"not yet"` until 56 weeks).
> 2. **Two-tier real-money bar:** Include Policy C's 6-family cross-family allowance at full Stage 4 size **plus** the
>    Canary-only check (Canary return `> 0` and no decay so losing Canary rules cannot graduate on backtest momentum).
> 3. **Stress & realism cases:** Include up to **10 tries per family** and the **stronger-filter case** so I can see
>    the true numbers for the exact setup before locking card (b).

## What the report should hold (the PC's reading; check it against the research-lab note before running)
- The same figures as the first request, for this exact setup: the false-pass rate on zero-skill rules (IR 0) and the
  pass rates at IR 0.8 and IR 1.1, each with the number of simulated rules behind it and its range, seeded.
- The 30-week gate under Option B stated apart: the share cut at 30 weeks (`t < 0`), the share held "not yet" to 56
  weeks, and how each zero-skill and skilled rule ends (passed, cut, failed at 56), so the cost of the longer hold is
  visible in weeks as well as in rates.
- The two-tier bar with Policy C's 6-family allowance at full Stage 4 size and the Canary-only check (Canary return
  above 0 and no decay); the Canary and Production rates shown apart, and how many rules the Canary-only check stops
  that would otherwise have graduated.
- Tries per family `N = 1, 2, 3, 5, 10`, and the stronger-filter case beside the base case, each named with its
  definition as the research-lab note gives it.
- Every assumption beside the figures (the measure, the week counts per stage, autocorrelation, skew and kurtosis, the
  decay check, how the DSR thresholds are worked out), as `research-principles.md` asks; the script and its output in
  `openspec/changes/research-lab/proofs/`, docs and proofs only, no code in `src/`. Report the numbers to the user
  before card (b) is locked.
