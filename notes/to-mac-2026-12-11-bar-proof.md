# To the Mac: a proof simulation before card (b) is locked (11 Dec 2026, 20:20 IST, from the PC)

A separate message, sent on the user's word. It is the user's request, word for word below, for `research-lab`'s
pass-bar decision (the D4 bar of `openspec/research-lab-redesign-2026-12-04.md`, decision 14.40). Run it on the Mac,
put the script and its output in `openspec/changes/research-lab/proofs/`, and report the numbers to the user before
card (b) is locked. Docs and proofs only; no code in `src/`.

## The user's request

> Before I lock card (b), run the proof simulation comparing our current D4 bar against a two-tier Canary-aware bar
> using deployed-capital active excess:
>
> 1. **Judge Stage 1 & Stage 2 rule promotion on deployed-capital beta-adjusted active excess** (keeping whole-book
>    post-tax return with 0% idle cash strictly for the 3-year portfolio goal tracker).
> 2. **Test a two-tier real-money bar** (with `N = 1, 2, 3, 5` tries per family):
>    - **Stage 2 -> Stage 3 Canary (`0.20R–0.25R` fixed micro-live probation, `D1` manual yes):** `DSR >= 0.90` (or
>      `t >= max(2.2, t_dsr_90)`) on Stage 1 OOS + Stage 2 paper, plus Stage 2's standalone floor (`>= 30` weeks,
>      `>= 20` holding weeks, `t_S2 >= 1.0`, decay check, `H5a` calibration).
>    - **Stage 3 Canary -> Stage 4 Production (`1.0R` sizing):** Canary execution/discretion gates (`H6a`, `H8a`) plus
>      `DSR >= 0.95` / `t >= max(2.75, t_dsr_95)` across cumulative OOS weeks (Stage 1 OOS + Stage 2 + Stage 3).
>
> Report the exact simulated **false-pass rate on zero-skill rules** vs. **pass rate on `IR = 0.8` (goal-sized) and
> `IR = 1.1` (strong) rules** for both bars so I can pick with real numbers.

## What the report should hold (the PC's reading of the request; check it against the note before running)
- Both bars side by side: today's D4 bar (`t >= max(3, t_dsr)` over at least 30 week clusters, DSR >= 0.95) and the
  two-tier bar (the Canary entry, then Production on the cumulative weeks), each for `N = 1, 2, 3, 5`.
- For each: the false-pass rate on zero-skill rules (IR 0), and the pass rate at IR 0.8 and IR 1.1, with the number of
  simulated rules behind each figure and its range; for the two-tier bar, the rate of reaching the Canary and of
  reaching Production stated apart.
- Every assumption written next to the figures (the measure: deployed-capital beta-adjusted active excess; the week
  counts of Stage 1 OOS, Stage 2 and Stage 3; autocorrelation; skew and kurtosis; the decay check's and `H5a`'s
  model; how `t_dsr_90`/`t_dsr_95` are worked out), as `research-principles.md` asks, seeded so it re-runs the same.
- The PC's own Slice 2 work does not depend on this: Slice 2 judges only its practice rule and builds no real-money
  bar (its decision 14.45 Q4).
