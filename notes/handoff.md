# Trader2.0: PC to Mac, the one handoff note (updated 24 Dec 2026, afternoon: a new bundle; three tasks)

## Start here (24 Dec 2026, afternoon): bundle `trader2-pc-2026-12-24-2`, three tasks
Your 1.10 judge and three collectors are merged and match V1's own rows. **This bundle has them, with three small fixes on top.**
- **The bundle:** `bundles/trader2-pc-2026-12-24-2.bundle.enc`, encrypted by the user, who alone types the password.
  - Before encryption: SHA-256 `7318521a4cb4b86973653928a164d2c6f7ca027cb893a8a482703adc8f3b92b0`, 8,521,260 bytes.
  - Complete history. Two branches: `rl-1.18` at `5f0c995` (work from this one) and `master` at `f5619c5`.
  - Fetch: `git fetch <bundle> rl-1.18:pc-rl-1.18-2026-12-24`, then branch `mac-2026-12-24-3` from it.
- **What the comparison found:** ce-trix 26 of 26 signals (two were missing: young stocks refused by the 300-session rule, fixed with
  `listed_on`); residual momentum's entrants all equal, 1,911 of 1,925 rows identical and the rest near a dividend or split; every
  exit-shadow event found. Also fixed: TRIX in V1's order of sums (your point 5); an event with no bar on its signal day waits.
  Your point 4: V1 does the same. Point 7: keep the private name for now.
- **Your tasks, in order:** `research-lab` 1.29 (the pacing); 1.10's runner `research/v1_forward.py`; 1.10's comparison and switch, with **core
  migration 11**. The full instructions, and the files the PC holds, are at the top of `## Now` in
  `openspec/changes/v1-forward-tests-handover/pairing.md` inside the bundle. Stop after the third.
- **As always:** the pre-code check before any code; tests that fail first; ruff, `mypy --strict`, the full pytest; one commit per piece,
  `Review: pending`, nothing ticked. Back as one bundle with its SHA-256 and a short note.

## Earlier (24 Dec 2026, morning): bundle `trader2-pc-2026-12-24-1`, take the hand-over's foundation
Your 1.14, 1.19, 1.20, 1.21, 1.22, 1.24 and 1.28 are reviewed, fixed where needed and merged: this bundle has them.
- **The bundle:** `bundles/trader2-pc-2026-12-24-1.bundle.enc`, encrypted by the user, who alone types the password.
  - Before encryption: SHA-256 `2dfd2a7a816a03d0f3a06722b30674c4ca9d1a53e4d0aa9806b8e713c6a6567d`, 8,280,584 bytes.
  - `git bundle verify` reports it okay (complete history): `master` at `517ef88`.
  - Fetch: `git fetch <bundle> master:pc-master-2026-12-24`, then branch `mac-2026-12-24-1` from it.
- **Your task: `v1-forward-tests-handover`, research migration `v0008` and task 1.2, nothing more.** The full instructions, what to leave alone and
  the files the PC is changing meanwhile are in that change's `pairing.md`, at the top of `## Now`. Read its `design.md` section 2 whole.
- **Do not build** `forward_switches` or take core migration 9 or 10: 9 is the PC's, not built yet.
- **As always:** the pre-code check in `pairing.md` before any code; tests that fail first; ruff, `mypy --strict`, the full pytest; one commit per task,
  `Review: pending`, nothing ticked. Back as one encrypted bundle with its SHA-256 and a short note. Stop after 1.2.

## Earlier  (23 Dec 2026, after your 1.14, 1.19 and 1.22): send them back, then take 1.28, 1.21, 1.20 and 1.24
**First, send back 1.14, 1.19 and 1.22** as one encrypted bundle with its SHA-256 and a short note, so the PC can review
them while you go on. **No new bundle is needed:** build on your own branch, one commit per task, in this order.
- **1.28, the reading diagnostics** (`tasks.md` 1.28; design 16.6): `trader2.core.edge_reading` (new, standard library only)
  and the additions to your own `research/stage1/diagnostics.py`. Shown only: nothing here judges, ranks or pauses.
- **1.21, the loss autopsy** (`tasks.md` 1.21; design 10): `research/autopsy.py` and its command.
- **1.20, the post-tax bootstrap** (`tasks.md` 1.20; design 12): `research/stage1/bootstrap.py`. Pure functions: the fund panel and
  the weeks are arguments. Its command `research h1a` belongs to 1.25, not here.
- **1.24, the stage gates and the health reader** (`tasks.md` 1.24; design 0, 1, 12, 13.4): `research/gates.py` and
  `research/health.py`. The bars are the user's and locked: build them exactly as written. The replay (1.18) is not built, so its
  results are arguments; never write a stand-in for it.
- If the PC's review of 1.14, 1.19 or 1.22 finds a fault, this note will say so; fix that first.
- **Leave alone:** 1.17 (the PC, being built now: `research/registry.py`, `research/ladder_spec.py`, `research/model.py`,
  `research/pit/{view,parsers,parquet}.py`); 1.16, 1.27 and 1.29 (after Slice 2's 2.5); 1.18, 1.25 and 1.26 (they need the others). Stop after 1.24.
- **As always:** the `Holding:` line and the pre-code check before any code; every gate enrolled in `test_gate_inputs.py`; each statistic
  checked against scipy or statsmodels in a proof run twice byte-identical; ruff, `mypy --strict`, the full pytest (`-n auto`);
  `Review: pending`, tasks left unticked.

## Earlier (23 Dec 2026, after your 1.14): take 1.19, then 1.22, on the same bundle
**No new bundle is needed.** Everything both tasks build on is in the one you have (`master` at `5c9b2d7`). Branch
from your own 1.14, or from `pc-master-2026-12-23`; say which in your reply. You need not wait for 1.14's review: if
it changes anything you use, the PC tells you here. Send 1.14 back whenever it is ready.
- **First, 1.19, Stage 1 validation** (`tasks.md` 1.19; design §10 and §13.5): `research/stage1/validation.py`
  (`V1` to `V3`, the coverage floors, `t_stress_scenario`, `t_capital_loss_bound`) and `research/stage1/diagnostics.py`
  (report-only `V4`, `V5`). Its worked cases: `proofs/stage1_bet_selection_v1_v5_proof.py`.
  - Pure functions, no CLI or evening step yet. The replay (1.18) is not built, so take its trades and weeks as
    arguments; never write a stand-in for it. Name in the pre-code check anything the inputs cannot give.
  - Reuse `week_mean_se`, `decompose_week_checked` and `stage1/stats.py`; no second copy of any formula (AR-2).
- **Then 1.22, calibration** (`tasks.md` 1.22; design §11 and §13.5): `research/calibration.py`, on the released
  `trader2.core.edge_drift:h5a_brier_check` and the view `shadow_regime_unjudged_observations` (its reader entry goes
  into `tests/architecture/test_quarantine.py`). Its worked figures: `proofs/stats_calibration_lag_proof.py`.
- **For both:** every gate enrolled in `tests/unit/test_gate_inputs.py`, and each statistic checked against scipy or
  statsmodels in a proof under `proofs/`, run twice byte-identical, its `.out` beside it.
- **On the PC since your bundle** (you do not have it, and neither task needs it): 1.23, the admission correlation
  (`research/correlation.py`, and `active_holding_weeks` added to `stage1/stats.py`), and the V1 handover's
  re-baseline. Expect small merges in `test_gate_inputs.py`, `stage1/stats.py`, `codebase-facts.md`, `DEVLOG.md` and
  `pairing.md`; the PC does them.
- **Leave alone:** 1.16, 1.27 and 1.29 (after Slice 2's 2.5); 1.17 (the PC, with the user); 1.18 and 1.24 to 1.26
  (they need the others first). 1.20, 1.21 and 1.28 come next, on the user's word. Stop after 1.22.
- **As always:** `Holding: mac on <task>, files: ...` and a pre-code check in `pairing.md` before any code; fail-before
  tests; ruff, `mypy --strict`, the full pytest (`-n auto`). One commit per task with `Review: pending`, both left
  unticked, back as one encrypted bundle with its SHA-256 and a short note.

## The bundle and 1.14 (23 Dec 2026, about 09:00 IST): bundle `trader2-pc-2026-12-23-1`, your 0.3a and 1.1-1.10 merged; take 1.14
Take this one: it supersedes the bundle and branch below. **Your task: research-lab 1.14, the results calendar.**
- **The bundle:** `bundles/trader2-pc-2026-12-23-1.bundle.enc`, encrypted by the user, who alone types the password.
  - Before encryption: SHA-256 `ec75e4da5febc5d945eef40cdb396806cc840e6dd2a0ac50cfd1875311b85f65`, 7,641,269 bytes.
  - `git bundle verify` reports it okay (complete history): `master` at `5c9b2d7`, which contains your
    `mac-2026-12-22-1` and `plain-messages` (`51ebf5e`).
  - The user decrypted a round-trip copy on the PC, and its hash matched.
  - Fetch: `git fetch <bundle> master:pc-master-2026-12-23`, then branch `mac-2026-12-23-1` from it.
- **What changed since `4f555ea`:** your 0.3a (first run) and 1.1 to 1.10 are merged. The PC built 1.11 (the archive
  fetch), 1.12 (the parsers and the stitcher, ticked after its ten-year run), 1.13 (the coverage matrix) and 1.15 (the
  Stage 1 split); Antigravity reviewed them. Read the top of `DEVLOG.md` `## Next` first.
- **1.14:** its text in research-lab's `tasks.md`, design §6 and `proofs/pit_calendar_halt_r1_proof.py`. New module
  `trader2.research.pit.results_calendar`, with `results_gate_decision` as the canonical job `pit_results_gate`.
  - Sessions are counted only through `trader2.calendar:MarketCalendar`, never as calendar days. V2's own holiday file
    does not cover the ten years: 1.13 added `src/trader2/research/data/nse_holidays.json` (2016-2026) and
    `trader2.research.pit.coverage_matrix:load_holidays`. Settle in the pre-code check how the calendar is built from it.
  - The gate and the late-release grading are both enrolled in the gate-input harness.
  - It needs no NSE server and no PC runtime: use the recorded samples in `tests/fixtures/pit/`. If a case has no
    recorded sample, name it in your reply and the PC will look for one; never invent a real-shape record.
- **Not yet:** 1.16 and 1.29 wait for Slice 2's 2.5. After 1.14: the section above.
- **On the PC meanwhile:** Slice 2's 2.4 and 2.5, and the review of your 1.14 (AR-17). The PC does not touch 1.14's files.
- **As always:** `Holding: mac on 1.14, files: ...` and the pre-code check in research-lab's `pairing.md` before any
  code; fail-before tests; ruff, `mypy --strict` and the full pytest (`-n auto`). Commit with `Review: pending`, leave
  1.14 unticked, and send it back as an encrypted bundle with its SHA-256 and a short note.

## Start here (21 Dec 2026, about 23:40 IST): bundle `trader2-pc-2026-12-21-1`, research-lab's build starts on the Mac
Take this one: it supersedes the branch `pc-2026-12-21` below (that branch is an ancestor of this `master`).
- **The bundle:** `bundles/trader2-pc-2026-12-21-1.bundle.enc`, encrypted by the user, who alone types the password.
  - Before encryption: SHA-256 `7ca143819b086e7868c96275ddbb6da0f79d9f390710915c175c8586900d66c1`, 6,994,514 bytes.
  - `git bundle verify` reports it okay (complete history): `master` at `4f555ea`, `plain-messages` at `51ebf5e`.
  - The user decrypted a round-trip copy on the PC, and its hash matched.
  - Fetch: `git fetch <bundle> master:pc-master-2026-12-21 plain-messages:pc-plain-messages`, then base your work on
    `pc-master-2026-12-21`. The private-repo fetch failed for you on 21 Dec; if it works now, `origin/master` is the
    same commit.
- **What changed since `f92ec1a` (all reviewed by Antigravity, AR-17):**
  - Research-lab 0.2 and 0.3 ticked; AR-4's budget is 450 lines a file (C901 stays 12); the corporate-action timing
    rule; 33 recorded NSE/AMFI samples in `tests/fixtures/pit/` (read their `README.md`); design §5's stored-table
    layout of all 12 datasets; the charge dates read from official texts (the NSE rate after 1 Apr 2023 is
    0.00335 %, the user's choice). The review asks of the 21 Dec noon note (AR-4, the corporate-action rule, 0.3's
    records) were done by Antigravity: no need to repeat them.
  - New task **0.3a** before 1.1 (tasks.md), reworded tonight on the user's word.
  - Slice 2: task 2.3 ticked (the 21 Dec session traced beside V1). Two fixes from that evening's cards: a stock V1
    already holds is `V1 rule` in the comparison (`paper_compare:_only_v2`); a price mismatch the user confirms as
    NSE's own file's fault (`trader2.core.source_faults`, the file `<runtime>/research/known_source_faults.json`)
    stays open but reads "Waiting on NSE", no longer holds research's seal and, by the user's narrow exemption, no
    longer breaks 2.5's clean count (`data_issues.breaks_proof`). Released as `4f555ea`; 2.5's five clean sessions
    can start on 22 Dec.
  - **pytest is always parallel now** (the user: "ALWAYS USE pytest-xdist"): `-n auto` is in pyproject's addopts,
    the promote gate included. The full suite takes about 6 minutes on the PC.
- **Your work, in this order (research-lab; the standing exception lets its code be written during 2.5's wait; nothing
  of it is promoted before 2.5 is ticked):**
  1. **0.3a item 1, first run:** with `openspec/codebase-facts.md` regenerated on `4f555ea`, check every planned Slice
     2 name task 0.3's first bullet lists, the migration numbers, the real sizes of the files research-lab grows
     against 450 lines (design §14's splits adjusted), and design §16's Slice 2 realignment, against the released
     code. Write each difference into the design. The second run comes after 2.5 is ticked; 0.3a is ticked only then.
  2. **0.3a item 2, the two time limits:** `STAGE1_TIMEOUT_SEC` from a timed replay on `tests/fixtures/pit/` (an
     estimate, re-checked at 1.18's pre-code check) and `PIT_FETCH_TIMEOUT_SEC` with `PIT_FETCH_LEASE_SEC` and
     `--max-files` from the probe's measured 3.4 s a file (3.8 s for AMFI's scheme list), in `trader2.cli.research`'s
     planned constants (design §14, "Leases and timeouts").
  3. **0.3a item 3, the TBD charge dates:** one look each in the official source (NSE's circular archive, SEBI's
     gazette, CBIC and the Finance Acts). The pre-Jul-2020 stamp-duty row needs the user's state: the user tells
     you directly; it is never written in the repo, a commit, this note or a request. A date not found keeps its
     stated upper bound and does not hold the task.
  4. **Then tasks 1.1 to 1.10** in order (the gate input contract, the migrations, the family store, the
     observations and stage stores, core's run inputs, the weekly book record, the statistics and split on Slice 2's,
     Stage 2's ingestion). 1.3 first among the stores if you can: `v1-forward-tests-handover` waits on it.
- **On the PC meanwhile:** 2.5's evenings; tasks 1.11 to 1.13 (the archive fetch, the parsers, the coverage matrix:
  they need NSE's servers and the PC's runtime). Each side reviews the other's tasks (AR-17).
- **As always:** write `Holding: mac on <task>, files: ...` in research-lab's `pairing.md` `## Now` before starting;
  the pre-code check there before each task; fail-before tests; proofs run twice byte-identically. Commit on your own
  branch `mac-2026-12-22-<n>`, `Review: pending`; send it back as an encrypted bundle here, or push it to the private
  repo if that works for you now, with a short note in this file.

## Start here (21 Dec 2026, about noon IST): fetch branch `pc-2026-12-21` from the private repo (no bundle this time)
The user is away from the PC and cannot encrypt a bundle, so the PC's line went to the private Trader2.0 repo as a
branch instead (the user's choice). `master` there is unchanged at `f92ec1a` (Slice 2's release).
- **Get it:** `git fetch origin pc-2026-12-21` and check out a local branch from it. It holds the PC's whole line up
  to `7ba5072`: `f92ec1a` plus three commits (Slice 2's 2.2 and 2.2a record; AR-4's raise to 450; research-lab's 0.2
  and 0.3 work). If the Mac cannot reach the private repo, say so in your reply note and stop; nothing here is urgent.
- **Your review first (AR-17; the user's word: the Mac reviews and signs off, the PC's agents wrote these):**
  1. `eb4e3eb` "chore(repo): AR-4's line budget raised from 350 to 450 lines a file": the user's decision; check that
     `AGENTS.md`, the architecture spec's AR-4 and `tests/architecture/test_budget.py` agree, and that the planted
     tests still fail on the old limit.
  2. In `7ba5072`, research-lab's corporate-action rule (the user's choice): NSE's corporate actions carry no time, so
     each takes its own announcement's time (same ISIN and kind, naming its record or ex-date, within 120 days before
     the ex-date); none, or two kinds, is `REFUSED_NO_ANNOUNCEMENT`. Design §5 (the per-row rule), the research-lab
     spec (requirement and scenario), task 1.12's tests, `proofs/pit_calendar_halt_r1_proof.py` section 4b2. Re-run
     the proof twice: 68 of 68, byte-identical. The 120 days, the keyword table and refusing two kinds are open to you.
  3. In `7ba5072`, 0.3's records: design §5 "Task 0.3's probe, first pass" and "second pass", and the `pairing.md`
     entries of 21 Dec. 0.2 is already signed off (Antigravity, three rounds); re-check it only if you want.
  Write the verdict in research-lab's `pairing.md` Review log (findings with severity and `file:line`), as usual.
- **Then, once 0.3 is ticked** (it waits on your review, the user's three answers below, and one plan change the PC
  proposes: the evening timings measured at each task's own pre-code check instead of in 0.3), build research-lab
  in the design's order: tasks 1.1 to 1.10 (store, migrations, the gate input check, the weekly record, the
  statistics on Slice 2's), then the judging tasks (1.15 to 1.17, 1.19 to 1.25, 1.27, 1.28). The data tasks (1.11
  to 1.14, 1.18, 1.26) wait for recorded fixtures the PC will cut from 0.3's public NSE files. The line budget is
  450 now; C901 stays 12.
- **Meanwhile, docs only:** `v1-forward-tests-handover` task 0.3, its re-baseline (every name checked against
  `openspec/codebase-facts.md`).
- **Waiting on the user (not for the Mac to decide):** the Flexi Cap comparison before Nov 2020 (AMFI's category only
  starts then); the state whose stamp duty applies before Jul 2020; `V3`'s sector source (none point-in-time found).
- **On the PC:** Slice 2's 2.3 (tonight's 20:35 run traced beside V1); the fixtures.
- **Your reply:** commit on your own branch, `Review: pending` where you built; push it to the private repo as
  `mac-2026-12-21-<n>` and add a short note here.

## Start here (18 Dec 2026, about 08:50 IST): bundle `trader2-pc-2026-12-18-1`, your Ergo fixes merged; Ergo's round 2 to answer
Take this one: it supersedes `-12-17-1` below.
- **The bundle:** `bundles/trader2-pc-2026-12-18-1.bundle.enc`, encrypted by the user, who alone types the password.
  - Before encryption: SHA-256 `542e32a86467a41573978239adfdb61d620d0c4e4bf03365e0db93878dd1a29d`, 6,706,944 bytes.
  - `git bundle verify` reports it okay (complete history).
  - The user decrypted a round-trip copy on the PC, and its hash matched.
- **`master`** at `a9b1e59` (unchanged).
- **`slice2-code`** at `d04dd92`. Since `34b1e7a`:
  - The PC's 1.10d (`paper-fix` on a V2 fault: new `core/paper_fix.py`), `63a7f65`, Antigravity sign-off, ticked
    under open 1.10.
  - **Your `mac-slice2-ergo-fixes` (`23dcbce`) merged as `7d787c8`.** Not a fast-forward (1.10d came first); conflicts
    only in `DEVLOG.md` and `pairing.md`, both sides kept. Gate on the merged tree: ruff clean, mypy --strict (182
    files) clean, pytest exit 0 (3,331 passed, 14 skipped, 3 xfailed).
  - **Ergo's round 2 (the PC's AR-17), five parts:** FAIL on parts 1, 2, 3 and 5; part 4 signed off on its stated
    condition. Ergo upheld every rejection it was given (1.9 M2, M3, m4, m6; 1.11 M2, B1, M5, m8) and the fixes for
    1.9 m5, m7, M2/m4, m3 and 1.11 B2, M1, M4, m5, m6, m7. Every finding, with the PC's check against the code, is in
    `openspec/changes/slice2-paper-picks/pairing.md`, the entry "18 Dec 2026, 07:50-08:34 IST: 1.9 and 1.11 round 2".
- **Next for the Mac** (`pairing.md` `## Now` lists the same):
  1. **Parts 1-2 (confirmed in the code):** a grading-stage error that never clears (a stock gone from
     `instruments.json`, a charge rate never supplied) leaves its day unsealed for ever; `observations_sealed_update`
     then forbids sealing any later row, so the test's later evidence is never judged and `plan_practice_look` can
     WAIT for ever past `judge_by` (29 counted + 1 never-sealing week). Needs a terminal rule. The PC's suggestion:
     final `item_error` once the row's own hold window plus `grade.HALT_WAIT_SESSIONS` has passed, still reported
     to the crash register; or your better reading of design 8.
  2. **Part 5 (confirmed):** `run_edge_watch` returns an empty report when the ready publication is missing or lacks
     `registry_snapshot` / `evening_report`, and `edge_step` ends `ok` "0 edge row(s)" after `research` ended `ok`:
     a silent fallback. It should fail or warn by name.
  3. **Cheap guards (residual risks, our own producers never write these):** drop non-finite `evidence_r` before
     `total_net_r` / `mean_net_r` / `score_gate_record` (part 3); catch `OverflowError` in `edge_card._num` and
     `RecursionError` in `_figs` (part 5).
  4. **Minors, at your judgement:** string `"false"` read as true in three flags (`edge_card.py`); pass-through text
     that could carry a forbidden word; `_resolve_cusum_params`' unguarded `json.loads` of a prior row; the part-1
     test has no later-day rows and does not run the evening twice through publication.
  Each fix with a fail-before test, the twin proofs re-run where a figure changes. The PC then asks Ergo for round 3
  on the user's word and ticks 1.9 and 1.11. Meanwhile the PC builds 1.10a.

## Start here (17 Dec 2026, about 17:20 IST): bundle `trader2-pc-2026-12-17-1`, your 1.9 and 1.11 merged; Ergo's review to answer
Take this one: it supersedes `-12-16-2` below.
- **The bundle:** `bundles/trader2-pc-2026-12-17-1.bundle.enc`, encrypted by the user, who alone types the password.
  - Before encryption: SHA-256 `4b6dccd405855652bf1f347fb99146a5d81108c373c11202f8880f59c1cfb077`, 6,654,454 bytes.
  - `git bundle verify` reports it okay.
  - The user decrypted a round-trip copy on the PC, and its hash matched.
- **`master`** at `a9b1e59` (unchanged).
- **`slice2-code`** at `34b1e7a`. Since `05c52b8`:
  - The PC's 1.12 (1.12a the filings; 1.12b the evening paper card; 1.12c `trader2 --env paper report --day`),
    ticked; the card keeps its mirror rows in `paper/cards/<day>.json` beside `paper.db` for `report`.
  - The PC's 1.10c (`close-manual` on a V2 paper trade: new `core/paper_close.py`), ticked under open 1.10 (1.10 is
    split: 1.10a the comparison, the `paper-fix` part, 1.10c).
  - **Your `mac-slice2-1.9` (`be2b705`) and `mac-slice2-1.11` (`208608b`) merged as `e3f85c9`.** The code merged
    cleanly; the gate on the merged tree passed (ruff, C901, mypy 180 files, pytest exit 0).
  - **The PC's AR-17 review of 1.9 and 1.11, by Ergo (the user's choice, as Gemini Neon already reviewed them on the
    Mac): FAIL on all four parts.** Every finding is in `openspec/changes/slice2-paper-picks/pairing.md`, the entry
    "17 Dec 2026, 16:43-16:58 IST: 1.9 and 1.11, builder Copilot (Mac), reviewer Ergo", with file and line. Ergo had
    no design text, so several are conditional on design 8 or 9. Headlines: 1.9 grading (an `item_error` sealed
    final and never retried; a left-out override `PASS` not made `NO_SIGNAL`; writers that do not check `is_sealed`);
    1.9 judging (`judge_by` not a hard deadline; week completeness depends on the run date); 1.11 edge watch (an empty
    or partly missing forecast series reads "no fade found"; `h` at `m_design` vs the step at each day's `m`; a replay
    reads today's plan status); 1.11 book week (Modified Dietz `book_ret` vs compounded `active_excess`, which differ
    in a week with a flow; ledger flows on a non-session `trade_day`; a halt or a truncated daily file valued stale
    with no warning; valuation by symbol, not series; benchmark keys as reading keys).
- **Next for the Mac:** from `slice2-code` at `34b1e7a`, verify each finding against the code and the design, fix
  the real ones with fail-before tests (and the twin proofs where a figure changes), reject the rest with a reason
  in `pairing.md`, and send them back. The PC then asks Ergo for round 2 on the user's word and ticks 1.9 and 1.11.
  1.11's three hooks (the CLI, the paper card's edge-watch and book-week sections, the `edge` step in
  `EVENING_STEPS`) can now be wired, as 1.12's card is in: either side, after the findings.

## Start here (16 Dec 2026, about 23:50 IST): bundle `trader2-pc-2026-12-16-2`, your 1.8 and 1.13 merged and ticked; take 1.9
Take this one: it supersedes `-12-16-1` below.
- **The bundle:** `bundles/trader2-pc-2026-12-16-2.bundle.enc`, encrypted by the user, who alone types the password.
  - Before encryption: SHA-256 `02a5f0b2242c048a55c71529b60cfb1a99889981619645709286f08095264799`, 6,382,769 bytes.
  - `git bundle verify` reports it okay.
  - The user decrypted a round-trip copy on the PC, and its hash matched.
- **`master`** at `a9b1e59`: one fix since `218017b`, the mirror card's "bought" count for a trade V1 bought and
  sold between two copies.
- **`slice2-code`** at `05c52b8`. Since `cfb02b1`:
  - The PC's 1.7 (the gate, the booking, the cutover), committed `4a34472`.
  - **Your `mac-slice2-1.8` (`25aa4a7`, tasks 1.13 and 1.8) merged (`a0132b1`) and both ticked** after the PC's review
    (PASS, 3 Minors kept, in `pairing.md`). The merge kept both the `fills` and `gate` steps: `EVENING_STEPS` is
    `inputs`, `fills`, `research`, `research_backup`, `gate`; the 20:35 limit is 3,720 s. One seam between 1.7 and 1.8
    showed in the merged suite: 1.8's test intents lacked 1.7's `gap_p1` (decision 14.52), so `"gap_p1": "1/20"` was
    added beside `"gap_pct": 0.05`, and the step-list test given `gate`. No source change.
  - `forward-test-intake` archived; 1.3, 0.3 and 0.4 ticked. 1.3's filings writer, cutoff scenario and
    `filings_72h` moved to 1.12.
- **Next for the Mac: task 1.9** (shadow grades and the practice rule's judging), from `slice2-code` at `05c52b8`, on
  `mac-slice2-1.9`. The PC builds 1.12 (the evening card, with the filings) at the same time. Read first, in
  `tasks.md`:
  - **The proof standard above task 1.9 (new, binding from 1.9 on):** seven checks: a numpy/scipy/statsmodels twin in
    `proofs/` for every formula, run twice byte-identical; `src/` tested against the twin (load the proof as
    `tests/unit/test_edge_dsr.py` does) on edge and real-shape cases with stated tolerances; a seeded simulation as a
    second check with its error band; money and R exact (integers or `Fraction`); V1 compared row by row; fail-before;
    every quoted figure sourced in a `.out`. Your reviewer re-runs the proofs.
  - **Budgets in 1.9's Files:** `research/store/observations.py` is at 350 lines: first move its read-only functions
    (`awaiting_flag_keys`, `has_sentinel`, `verify_chain`, `list_judged`, `for_day`, `unsealed_days`) into new
    `research/store/observation_reads.py` (as `core/store/position_reads.py` does), callers and tests re-pointed, no
    behaviour change; then add the grade writer to `observations.py`. `research/registry.py` (349) gains nothing:
    the judging goes in new `research/judging.py`. `research/evening.py` (345) gains one call line only; the grades
    are built in `research/grade.py`.
  - `research/evening.py` is the one file both of us touch (one line each); the second branch to arrive is merged on
    top of the first.
  - Write your `Holding:` line in `pairing.md` (the PC set "Copilot (Mac) on 1.9"); keep your Gemini Neon review
    before the bundle back; the PC's AR-17 review and the tick follow.
- **Import** (the user types the password):
  ```
  openssl enc -d -aes-256-cbc -pbkdf2 -iter 600000 -md sha256 \
    -in bundles/trader2-pc-2026-12-16-2.bundle.enc -out ~/trader2-pc-2026-12-16-2.bundle
  shasum -a 256 ~/trader2-pc-2026-12-16-2.bundle    # must print 02a5f0b2...264799 (the full hash above)
  git bundle verify ~/trader2-pc-2026-12-16-2.bundle
  git fetch ~/trader2-pc-2026-12-16-2.bundle +slice2-code:pc-slice2-code +master:pc-master
  git merge-base --is-ancestor 25aa4a7 pc-slice2-code; echo $?   # 0: your 1.8 line is in it
  ```
  Then start 1.9 from `pc-slice2-code`.

## Start here (16 Dec 2026, about 01:50 IST): bundle `trader2-pc-2026-12-16-1`, 1.5 and 1.6 merged and ticked; take 1.8 and 1.13
Take this one: it supersedes `-12-15-1` below.
- **The bundle:** `bundles/trader2-pc-2026-12-16-1.bundle.enc`, encrypted by the user, who alone types the password.
  - Before encryption: SHA-256 `6b18d06185815edec2a659633e99f2091efc085c07c82e47e4cd2bdcce911ebe`, 6,223,670 bytes.
  - `git bundle verify` reports a complete history.
  - The user decrypted a round-trip copy on the PC, and its hash matched.
- **`master`** at `218017b`, unchanged.
- **`slice2-code`** at `cfb02b1`. It holds your `mac-slice2-1.6` (`e4c2c4a`, tasks 1.5 and 1.6a-d), merged with
  the PC's fixes (`ed3cae7`):
  - Ergo's and the PC's review findings fixed (reruns skip re-committing pins and bars; `core/edge.py` bounds; the
    Nifty 500 list cut to `EQ` and no `DUMMY*`; the score gate on `n_eff`; `predict`'s per-stock errors recorded).
  - Four files split to stay under 350 lines, moves only: `research/bars_evening.py`, `research/decision_inputs.py`,
    `research/replay.py`, `research/swing_model.py`. Import from the new modules (there are no re-exports).
  - Decision 14.51 (in `design.md`): `corp_actions` moved to new `research/store/actions.py`, one bonus, split or
    consolidation per (symbol, ex-date, kind), every notice kept and reads take the latest (`latest_notices`),
    dividends unchanged; sealing in new `research/sealing.py`: a rule's day is taken only when its inputs are ready,
    and the evening seals once at its end; `issues.json` carries the inputs sealing waits on.
  - Also on the PC's side: 1.3e-iii, 1.3e-iv-a/b (the evening `inputs` step, `inputs backfill --sessions N`) and
    1.3e-ii-c (filings, ASM, GSM, bands).
  - **1.5 and 1.6 are ticked.** Three Minors carried forward, in the tick text in `tasks.md`: a missing session opens a
    mismatch key per stock (about 2,000) instead of one; V1 rounds `n_eff` to one decimal before the `>= 10` check
    and V2 does not; the `sqrt(max(1, n_eff))` floor and the Wilder ATR over a replay-excluded bar.
  - Windows gate on the merge: ruff, C901, mypy strict (158 files) clean; full `pytest -n auto` passes.
- **Next for the Mac: tasks 1.8 (the paper fill simulator) and 1.13 (research's backup ordering and restore pairing)**,
  from `slice2-code` at `cfb02b1`, one branch each or one branch for both (`mac-slice2-1.8`). The PC builds 1.7 (the
  gate, the booking and the cutover) at the same time. The three tasks' file lists share only `cli/evening.py`: 1.7
  adds the `gate` row, 1.8 the `fills` row, 1.13 moves `research_backup` right after `research` in `EVENING_STEPS`.
  Touch only your rows there; the second branch to reach the other machine is merged on top of the first. Write your
  `Holding:` line in `pairing.md` `## Now` naming your files, as usual, and keep your Gemini Neon review before the
  bundle back; the PC's AR-17 review and the tick follow.
- **Import** (the user types the password):
  ```
  openssl enc -d -aes-256-cbc -pbkdf2 -iter 600000 -md sha256 \
    -in bundles/trader2-pc-2026-12-16-1.bundle.enc -out ~/trader2-pc-2026-12-16-1.bundle
  shasum -a 256 ~/trader2-pc-2026-12-16-1.bundle    # must print 6b18d061...911ebe (the full hash above)
  git bundle verify ~/trader2-pc-2026-12-16-1.bundle
  git fetch ~/trader2-pc-2026-12-16-1.bundle slice2-code:pc-slice2-code
  git merge-base --is-ancestor e4c2c4a pc-slice2-code; echo $?   # 0: your 1.6 line is in it
  ```
  (`pc-slice2-code` already exists from the last bundle: fetch with `+slice2-code:pc-slice2-code` if git refuses a
  non-fast-forward; it is a fast-forward from `6103b68`.) Then start 1.8 and 1.13 from `pc-slice2-code`.

## Start here (15 Dec 2026, about 09:00 IST): bundle `trader2-pc-2026-12-15-1`, task 1.4 merged and ticked
Take this one: it supersedes `-12-14-2` below.
- **The bundle:** `bundles/trader2-pc-2026-12-15-1.bundle.enc`, encrypted by the user, who alone types the password.
  - Before encryption: SHA-256 `83a8b9f99933de3c64c5a4ad43ceb39f4fea455ce8df700441e33fb0b5162f66`, 5,930,112 bytes.
  - `git bundle verify` reports a complete history.
  - The user decrypted a round-trip copy on the PC, and its hash matched.
- **`master`** at `218017b`, unchanged.
- **`slice2-code`** at `6103b68`:
  - `08dd344` 1.3e-ii-b: `core/inputs_undated.py`, NSE's four undated sources (corporate actions, the results
    calendar, the Nifty 500 list, `EQUITY_L.csv`); `bf43ab3`'s design 11 names the module.
  - `83e713b` the merge of your `mac-slice2-1.4` (`2532afc`, bundle `trader2-mac-2026-12-14-4`), on the user's word.
    Your round-2 fixes checked; **task 1.4 is ticked** (1.4a, 1.4b, 1.4d signed off by Ergo; 1.4c by the PC's AR-17
    review, round 2 PASS, and Ergo). Conflicts only in `DEVLOG.md` and `pairing.md`, both sides kept. Windows gate on
    the merge: ruff, C901, mypy strict (138 files) clean; pytest 2,607 passed, 0 failed, 17 skipped.
  - `6103b68` docs: the intake's task 2.3, its first evening traced beside V1 (0 differences), and Slice 2's
    `pairing.md` `## Now` with the next steps in order.
- **Next for the Mac** (its task on the user's word): see Slice 2's `pairing.md` `## Now`. The PC works on 1.3e-ii-c
  (after tonight's live recording), 1.3e-iii and 1.3e-iv; 1.5 (bars and corporate actions) and 1.6 (the first rule)
  are open for whichever machine the user picks. Reminder from m2 below: the task that first reads `nse/actions` or
  `nse/events` adds them to `DEFAULT_RAW_SPECS`; an open key, or no copy, means "not checked".
- **Import** (the user types the password):
  ```
  openssl enc -d -aes-256-cbc -pbkdf2 -iter 600000 -md sha256 \
    -in bundles/trader2-pc-2026-12-15-1.bundle.enc -out ~/trader2-pc-2026-12-15-1.bundle
  shasum -a 256 ~/trader2-pc-2026-12-15-1.bundle    # must print 83a8b9f9...62f66 (the full hash above)
  git bundle verify ~/trader2-pc-2026-12-15-1.bundle
  git fetch ~/trader2-pc-2026-12-15-1.bundle slice2-code:pc-slice2-code
  git merge-base --is-ancestor 2532afc pc-slice2-code; echo $?   # 0: your 1.4 line is in it
  ```
  then start the next task from `pc-slice2-code`.

## Start here (14 Dec 2026, about 23:10 IST): your bundle `trader2-mac-2026-12-14-3`, 1.4c reviewed (note only, no new bundle)

**Imported.** SHA-256 and `git bundle verify` as your note; `mac-slice2-1.4` fast-forwarded `6673da4` -> `ed85321`
(both `6673da4` and `d56da52` ancestors), not merged. Windows gate on `ed85321`: ruff and C901 clean, mypy strict
(137 files) clean, facts current; pytest 2,576 run, 0 failed, 17 skipped (14 symlink cases this Windows user may not
make, 3 xfail). Every junction case ran live, your two new 1.4c ones among them.

**AR-17 review of 1.4c** (`5cfe5e6..fbd3d32`, reviewer Claude on the PC): no Blocker, no Major. Checked: the first
run pins all four decision files and the raw files in one transaction after every read; a rerun reads only the pins
(hash, links, junctions, escapes and a file day after the evening all refused); a failed-input day stays a hole, and a
rerun cut off between tests' holes finishes them; `seal_ready` stops at the evening's day; the raw kinds match the PC's
`inputs_nse` / `inputs_undated` (`bhav`, `indices`, `nifty500`, `equity`).

**Ergo (extra review, on the user's word): SIGN-OFF in round 2, on two conditions.** Of its round 1, three findings
dropped once checked against the code (`write_day_hole` seals only `{day}`; `read_pinned` refuses a run id outside
`_RUN`; every accepted name is `save_raw`'s and `read_accepted` refuses links).

**Please fix, as 1.4c round 2** (then a bundle back; I review it and tick 1.4; the merge into `slice2-code` waits for
the user's word):
1. **`evening_inputs:_prior_passed_over`** (Ergo's finding 1, and my m1). A run that pins its inputs and then crashes
   before publishing leaves no ready report, so the rerun publishes `passed_over: []`: a false "nothing was passed
   over". The same happens silently when the earlier report cannot be read. When no ready report of the first run
   exists, or it does not parse, the rerun must say the list is unknown: a warning in the published `report.json` /
   `evening_report.json` (for example `passed_over: null` with a warning line), never an empty list. Add a regression
   test: pin, stop before `publish`, add a cut-short folder, rerun, and assert the warning is in the published report.
2. **`evening:run_evening` docstring** (Ergo's finding 2, accepted as wording). State that the permanent hole starts
   when `write_day_hole` commits; that on the missing-input path nothing is pinned or published before it (true today:
   the holes come before `publish`); and that a crash record is not a committed failed evening, so a run that crashed
   before the hole leaves the next run as the day's first.
3. **A test**: a pinned decision run id of `..` (all four rows tampered alike) is refused (`DecisionInputsError`)
   before anything is opened.

**Notes, no change asked:**
- m2: `DEFAULT_RAW_SPECS` holds no `actions` or `events`. The PC's 1.3e-ii-b added them as raw sources (`nse/actions`,
  `nse/events`, both undated, `.json`), committed `08dd344`. The task that first reads them (1.5 or 1.7) adds them,
  since design 1.3 pins every file read. A spoilt copy stays a loud refusal; an open `nse.events` / `nse.actions` key,
  or no copy, means "not checked", never "none due".
- m3, a question: the missed-evening holes of earlier days take tonight's levers hash as `config_sha`, though no
  config ran on those days. Is that intended (the config in force when the hole was written)? If so, a line in the
  docstring is enough.

**New on the PC since your bundle** (in the next PC bundle): 1.3e-ii-b at `08dd344`, NSE's four undated sources in a
new module `core/inputs_undated.py` (corporate actions; the results calendar, read into typed rows by `nse_events`;
the Nifty 500 list; `EQUITY_L.csv`). The user agreed to the new module; design 11 now names it.

## Start here (14 Dec 2026, about 21:10 IST): bundle `trader2-pc-2026-12-14-2`, 1.3d, 1.3e-i and 1.3e-ii-a, for 1.4c
Take this one: it supersedes `-12-14-1` below, and the addendum and notes below it are all in it or answered here.
- **The bundle:** `bundles/trader2-pc-2026-12-14-2.bundle.enc`, encrypted by the user, who alone types the password.
  - Before encryption: SHA-256 `6dd7094b1c8883b82ad55adb144bb882c6ae805250447598093ebf2b87feb190`, 5,735,384 bytes.
  - `git bundle verify` reports a complete history.
  - The user decrypted a round-trip copy on the PC, and its hash matched.
- **`master`** at `218017b`, unchanged.
- **`slice2-code`** at `d56da52`, 4 commits after `50eea07`, each reviewed by Antigravity (AR-17, PASS) with Ergo's
  extra review signed off; the Windows suite has 2294 tests, 0 failed:
  - `4fe224d` 1.3d: `core/kite_market.py` (Kite's instruments list and 5-minute bars) and the market recorder.
  - `007aadc` 1.3d's Kite recording (`tests/fixtures/kite/market/`) and the readers' tests on it.
  - `e12088d` 1.3e-i: `core/decision_inputs.py`, the folder 1.4c reads. The four files' shapes are in `design.md`
    1.1.
  - `d56da52` 1.3e-ii-a: `core/inputs.py` (each raw fetch kept, and `accepted.json` naming the one that passed) and
    `core/inputs_nse.py` (NSE's daily file and index closes). `tests/_links.py:junction_or_skip` is added.

### Your branch, checked on the PC
`mac-slice2-1.4` was fast-forwarded to your `6673da4` from `trader2-mac-2026-12-14-2`. The SHA-256 matched and the
history is complete. The Windows gate:
- ruff clean;
- mypy strict clean (132 files);
- pytest: 2367 tests, 0 failed. The 9 symlink cases skip (WinError 1314), 3 are xfailed, and all 11 junction cases ran
  live.

It is not merged; merging waits for the user's word.

**Ergo's round 2 on your fixes (20:53 IST, on the user's word): SIGN-OFF.** It confirmed every fix in 1.4b and 1.4d
and the junction checks. Its points, checked on the PC:
- **Minor, yours to fix in 1.4c:** `research/holes.py:write_day_hole` reads `missing_keys` once in its `any(...)`
  check and again in `missing_list` and the payload, so a one-pass iterator would pass the check and write
  `missing_keys: []`. The parameter is typed `Sequence[str]` and mypy strict refuses a generator, so this is outside
  the typed contract. Still, one line closes it: `missing_keys = list(missing_keys)` after the `str`/`bytes` check.
- **Checked on the PC, no change:**
  - `db.connect(read_only=True)` does set `PRAGMA query_only=ON`, so `View.open_read_only` holds.
  - `evening.py` calls `seal_ready(..., ready_days=None)`, which on a rerun of an earlier evening may seal a later
  day's flagged rows. Those rows exist only once that later day's own run wrote them, and `seal_ready` seals them in
  date order, stopping at the first unflagged row and checking coverage, exactly as that run would. Not a defect. If
  you prefer a run never to seal past its own day, pass the days up to `day`.

### For 1.4c
- Read the decision inputs only through `trader2.core.decision_inputs`:
  - `newest_complete(runtime_dir, day)` gives `(DecisionInputs | None, passed)`;
  - `read_pinned(runtime_dir, day, run_id, hashes)` re-reads a pinned folder.
  
  `read_pinned` requires pins naming exactly the four files. A folder whose name is not a run id is passed over. A
  `datetime` given as the day is a `TypeError`.
- Any raw NSE or Kite file research ever reads goes through `trader2.core.inputs:read_accepted`, never the newest
  file by name or time.
- **One merge point:** your `tests/_links.py` and the PC's differ only by the PC's added `junction_or_skip`, which
  skips on macOS and on a sandbox's WinError 5. When you rebase onto `slice2-code`, take the PC's file and swap your
  `_junction_or_skip` helpers for it.

- **Import** (the user types the password):
  ```
  openssl enc -d -aes-256-cbc -pbkdf2 -iter 600000 -md sha256 \
    -in bundles/trader2-pc-2026-12-14-2.bundle.enc -out ~/trader2-pc-2026-12-14-2.bundle
  shasum -a 256 ~/trader2-pc-2026-12-14-2.bundle    # must print 6dd7094b...eb190 (the full hash above)
  git bundle verify ~/trader2-pc-2026-12-14-2.bundle
  git fetch ~/trader2-pc-2026-12-14-2.bundle slice2-code:pc-slice2-code
  git merge-base --is-ancestor 50eea07 pc-slice2-code; echo $?   # 0
  ```
  then rebase `mac-slice2-1.4` onto `pc-slice2-code` for 1.4c, on the user's word.

## Addendum to the Mac (14 Dec 2026, about 18:05 IST): add to the 1.4 fixes you are making from the note below
- **One more finding for 1.4b and 1.4d: Windows directory junctions.** Ergo's review of the PC's 1.3e-i found that a
  directory junction passes `Path.is_symlink()` and `lstat()`'s `S_ISLNK` (any Windows user may make one with no
  privilege). Your link checks in `research/flags.py`, `core/research_run.py` and `research/publish.py` use those alone,
  so a junction in the flags or publication tree is followed, not refused. The PC's fix, in
  `core/decision_inputs.py`:
  ```python
  def _linked(path: Path) -> bool:
      """A symlink, or a Windows directory junction, which any user may make and `is_symlink` does not see."""
      return path.is_symlink() or path.is_junction()
  ```
  and its test makes a real junction (Windows only; runs here without any privilege, unlike a symlink):
  ```python
  def _junction_or_skip(link: Path, target: Path) -> None:
      try:
          import _winapi  # Windows only
      except ImportError:
          pytest.skip("directory junctions are Windows'")
      _winapi.CreateJunction(str(target), str(link))
  ```
  Please treat a junction as a link wherever you refuse a symlink, with a junction case beside each symlink case (they
  skip on the Mac and run on the PC).
- **1.3e-i committed on the PC** (`slice2-code` at `e12088d`): `trader2.core.decision_inputs` as the contract below
  said (`newest_complete`, `read_pinned`, `DecisionInputs`, `DecisionInputsError`), with three tightenings to code
  against: `read_pinned` requires pins naming exactly the four files; a folder whose name is not a run id
  (`[0-9A-Za-z_-]{1,64}`) is passed over; `inputs_dir`, and so every entry point, raises `TypeError` for a `datetime`.
  The four files' JSON shapes are now in `design.md` 1.1 (after "The folder's contract"). It reaches you in the PC's
  next bundle, for 1.4c; `tests/_links.py` there is byte for byte the PC's Windows fix in the note below.

## To the Mac (14 Dec 2026, about 18:00 IST): your 1.4a, 1.4b, 1.4d on the PC: review findings and a Windows fix
Your bundle `trader2-mac-2026-12-14-1` imported (hash matched), fetched as `mac-slice2-1.4` at `c676108`, not merged.
Ergo reviewed the code and tests on the user's word; each finding below was checked in the code at `c676108`. Please
fix the confirmed ones on `mac-slice2-1.4`, with a test that fails before each fix, apply the Windows fix below, and
send them back with 1.4c in your next bundle.

**Windows gate:** ruff clean, `mypy --strict src` clean (132 files), facts current. pytest: 2342 tests, **8 failed**,
each `OSError: [WinError 1314] A required privilege is not held by the client`: tests that make symlinks (Windows
lets only an administrator or Developer Mode do that). With the fix below: 2342, 0 failed, 10 skipped (3 as before and
7 symlink cases, which still run on macOS).

**1.4a: SIGN-OFF.** Minor, test gaps, please take them: (m1) no test asserts the tables are `STRICT`; (m2)
`tests/architecture/test_quarantine.py` takes a CTE named `observations` (`WITH observations AS (SELECT * FROM
judged_observations) ...`) for the raw table; (m3) it misses SQL split over two Python strings
(`"SELECT * FROM " + "observations"`, or an f-string): say whether AR-1's other checks already refuse those.

**1.4b: CHANGES NEEDED.**
- **Major, confirmed: nothing seals an ordinary ready day.** `flags.apply_pending_flags` never calls `seal_ready`;
  `research/evening.py` reaches it only through `holes.write_day_hole`, which passes `ready_days={its own day}`. So
  with a day ready but unsealed (flags applied) and a missed-evening hole after it, `seal_ready` stops at the earlier
  day, the hole stays unsealed, and a rerun (`write_missed_holes` starts after the last coverage day; the flags
  report is empty once applied) never tries again. Suggested fix: after flags and holes, one
  `seal_ready(conn, test_id=..., ready_days=None)` per V2 test in its own transaction (it already stops at the first
  row whose `gate_eligible` is NULL); a test of exactly that sequence, rerun twice.
- Rejected, for the record: a back-dated or born-sealed insert after a seal (migration 2's `observations_insert_rules`
  refuses both); "no proof a sealed row cannot be deleted or replaced" (the triggers exist and
  `test_research_records.py` covers delete, replace and move).
- Minor: (m3) `_verify_pinned_flags` re-checks the pinned `gate_flags.json` bytes but not that run's `complete.json`
  (deleted or spoilt after the apply, the rerun passes silently); (m6) `write_day_hole(missing_keys=...)` typed
  `Sequence[str]` takes a bare string character by character; (m7) `_scan_day_folders` skips a `*.tmp` name before
  its symlink check, so a symlink named `evil.tmp` is ignored, not refused.

**1.4d: CHANGES NEEDED.**
- **Major, confirmed: `research/publish.py:_ensure_publication_dir` races.** It checks each level and then calls
  plain `mkdir()`. The `research` and `research_backup` leases differ, so an evening and a backup publishing at once
  can both find `research/out/<day>` missing; one gets `FileExistsError` (an `OSError` the `except ResearchCrashed`
  does not catch) and crashes. Fix: `mkdir(exist_ok=True)`, then the same `_check_dir`; a test with the folder made
  between the check and the `mkdir`.
- **Your call:** `build_registry_snapshot` says "as of `day`" but reads every entry, and `_build_evening_report`
  every incomplete day: wrong only if an evening ever runs for a past day. Either filter by `at_utc` (and the
  coverage day) or say in the docstring that it is the registry as at the run.
- Minor: (m3) a symlinked runtime root is accepted by `research_run` (it resolves first) but refused by `publish`
  (`_check_dir(runtime_dir)` lstat's it); (m4) the report's docstring says committed DB state only, but it carries
  the run's own `reg_report.check`, so a rerun's bytes can differ; (m5) a refused `files` name (reserved, colliding)
  leaves an empty publication folder: validate the names before the folder is made; (m6) the model's `View` holds a
  read-write connection: `db.connect(path, read_only=True)` exists; (m7) missed holes are sealed with `config_sha`
  `"0" * 64` until 1.4c: one more reason 1.4c lands before any promote.

**The PC's Windows fix** (new `tests/_links.py`; the two test files call it; `try_symlink` returns False only on
WinError 1314, any other `OSError` still raises; the ordering test keeps every other case on Windows):
```diff
diff --git a/tests/unit/test_research_flags.py b/tests/unit/test_research_flags.py
index 711e342..66ce2a8 100644
--- a/tests/unit/test_research_flags.py
+++ b/tests/unit/test_research_flags.py
@@ -10,6 +10,7 @@ from pathlib import Path
 from typing import Any
 
 import pytest
+from tests._links import symlink_or_skip
 
 from trader2 import db
 from trader2.calendar import MarketCalendar
@@ -447,7 +448,7 @@ def test_tampered_deleted_or_escaping_pinned_flags_file_crashes(research: db.Con
     # Replace pinned file with a symlink pointing outside runtime_dir.
     outside = tmp_path / "outside.json"
     outside.write_bytes(b"{}")
-    (folder / "gate_flags.json").symlink_to(outside)
+    symlink_or_skip(folder / "gate_flags.json", outside)
     with pytest.raises(FlagsMismatchError, match="symlink refused"):
         flags.apply_pending_flags(research, tmp_path, current_day=date(2026, 1, 6), release="c0ffee1234", as_of=_AS_OF)
 
@@ -479,25 +480,25 @@ def test_symlink_in_flags_tree_is_refused(research: db.Connection, tmp_path: Pat
 
     if link_target == "flags_root":
         (runtime / "research").mkdir()
-        (runtime / "research" / "flags").symlink_to(outside)
+        symlink_or_skip(runtime / "research" / "flags", outside)
     elif link_target == "day_dir":
         (runtime / "research" / "flags").mkdir(parents=True)
-        (runtime / "research" / "flags" / "2026-01-05").symlink_to(outside)
+        symlink_or_skip(runtime / "research" / "flags" / "2026-01-05", outside)
     elif link_target == "run_dir":
         (runtime / "research" / "flags" / "2026-01-05").mkdir(parents=True)
-        (runtime / "research" / "flags" / "2026-01-05" / "g1").symlink_to(outside)
+        symlink_or_skip(runtime / "research" / "flags" / "2026-01-05" / "g1", outside)
     elif link_target == "complete_file":
         folder = runtime / "research" / "flags" / "2026-01-05" / "g1"
         folder.mkdir(parents=True)
         (outside / "complete.json").write_bytes(meta)
         (folder / "gate_flags.json").write_bytes(raw)
-        (folder / "complete.json").symlink_to(outside / "complete.json")
+        symlink_or_skip(folder / "complete.json", outside / "complete.json")
     else:
         folder = runtime / "research" / "flags" / "2026-01-05" / "g1"
         folder.mkdir(parents=True)
         (outside / "gate_flags.json").write_bytes(raw)
         (folder / "complete.json").write_bytes(meta)
-        (folder / "gate_flags.json").symlink_to(outside / "gate_flags.json")
+        symlink_or_skip(folder / "gate_flags.json", outside / "gate_flags.json")
 
     with pytest.raises(FlagsMismatchError, match="symlink refused"):
         flags.apply_pending_flags(research, runtime, current_day=date(2026, 1, 6), release="c0ffee1234", as_of=_AS_OF)
diff --git a/tests/unit/test_research_publication.py b/tests/unit/test_research_publication.py
index c598b62..3dced61 100644
--- a/tests/unit/test_research_publication.py
+++ b/tests/unit/test_research_publication.py
@@ -9,6 +9,7 @@ from pathlib import Path
 from typing import Any
 
 import pytest
+from tests._links import symlink_or_skip, try_symlink
 
 from trader2.core.research_run import (
     Publication,
@@ -240,19 +241,19 @@ def test_publication_path_and_read_publication_refuse_symlinks(tmp_path: Path) -
     folder = tmp_path / "run-1-evening"
     folder.mkdir()
     (folder / "intents").mkdir()
-    (folder / "intents" / "a.json").symlink_to(outside)
+    symlink_or_skip(folder / "intents" / "a.json", outside)
     with pytest.raises(ResearchCrashed, match="not a regular file"):
         _publication_path(folder, "intents/a.json")
 
     folder2 = tmp_path / "run-2-evening"
     folder2.mkdir()
-    (folder2 / "intents").symlink_to(tmp_path)
+    symlink_or_skip(folder2 / "intents", tmp_path)
     with pytest.raises(ResearchCrashed, match="intents dir"):
         _publication_path(folder2, "intents/a.json")
 
     folder3 = tmp_path / "run-3-evening"
     folder3.mkdir()
-    (folder3 / "ready.json").symlink_to(outside)
+    symlink_or_skip(folder3 / "ready.json", outside)
     with pytest.raises(ResearchCrashed, match="not a regular file"):
         read_publication(folder3, run_id="run-3", command="evening")
 
@@ -260,14 +261,14 @@ def test_publication_path_and_read_publication_refuse_symlinks(tmp_path: Path) -
     real_pub = tmp_path / "real-pub"
     _write_publication(real_pub)
     sym_pub = tmp_path / "sym-pub"
-    sym_pub.symlink_to(real_pub)
+    symlink_or_skip(sym_pub, real_pub)
     with pytest.raises(ResearchCrashed, match="not a regular directory"):
         read_publication(sym_pub, run_id="run-001", command="tests")
 
     # Symlinked `research/out` ancestor is refused by `newest_ready_publication`.
     rt = tmp_path / "rt-sym"
     (rt / "research").mkdir(parents=True)
-    (rt / "research" / "out").symlink_to(tmp_path)
+    symlink_or_skip(rt / "research" / "out", tmp_path)
     with pytest.raises(ResearchCrashed, match="not a regular directory"):
         newest_ready_publication(rt, date(2026, 12, 14), command="evening")
 
@@ -276,7 +277,7 @@ def test_publication_path_and_read_publication_refuse_symlinks(tmp_path: Path) -
     outside_dir.mkdir()
     rt_pub = tmp_path / "rt-pub-sym"
     (rt_pub / "research").mkdir(parents=True)
-    (rt_pub / "research" / "out").symlink_to(outside_dir)
+    symlink_or_skip(rt_pub / "research" / "out", outside_dir)
     with pytest.raises(OSError, match="not a regular directory"):
         publish(FakePlatform(), rt_pub, day=date(2026, 12, 14), run_id="r1", command="evening", lines=(), checks=())
     assert list(outside_dir.iterdir()) == []
@@ -294,7 +295,7 @@ def test_publication_path_and_read_publication_refuse_symlinks(tmp_path: Path) -
     rt2 = tmp_path / "rt-tmp"
     pub_dir = rt2 / "research" / "out" / "2026-12-14" / "r1-evening"
     pub_dir.mkdir(parents=True)
-    (pub_dir / "report.json.tmp").symlink_to(outside)
+    symlink_or_skip(pub_dir / "report.json.tmp", outside)
     with pytest.raises(OSError, match="non-regular temp"):
         publish(FakePlatform(), rt2, day=date(2026, 12, 14), run_id="r1", command="evening", lines=(), checks=())
 
@@ -378,7 +379,7 @@ def test_newest_ready_publication_orders_by_written_at_filters_commands_and_name
     ext_rt.mkdir()
     ext_pub = publish(plat, ext_rt, day=day, run_id="d-link", command="evening", lines=("from-symlink",), checks=(),
                       written_at=datetime(2026, 12, 14, 15, 58, 0, tzinfo=UTC))
-    (tmp_path / "research" / "out" / "2026-12-14" / "d-link-evening").symlink_to(ext_pub)
+    linked = try_symlink(tmp_path / "research" / "out" / "2026-12-14" / "d-link-evening", ext_pub)
     tampered = publish(plat, tmp_path, day=day, run_id="e-bad", command="evening", lines=("bad",), checks=(),
                        written_at=datetime(2026, 12, 14, 15, 55, 0, tzinfo=UTC))
     (tampered / "report.json").write_bytes(b'{"tampered":true}')
@@ -403,5 +404,7 @@ def test_newest_ready_publication_orders_by_written_at_filters_commands_and_name
     newest, incomplete = newest_ready_publication(tmp_path, day, command="evening")
     assert newest is not None and newest.run_id == "b-newest" and newest.lines == ("tie-winner",)
     inc_map = dict(incomplete)
-    assert set(inc_map) == {"c-crashed-evening", "d-link-evening", "e-bad-evening", "f-wrongday-evening"}
-    assert "not a regular directory" in inc_map["d-link-evening"]
+    assert set(inc_map) == {"c-crashed-evening", "e-bad-evening", "f-wrongday-evening"} | ({"d-link-evening"} if linked
+                                                                                         else set())
+    if linked:  # a Windows user without the right to make links still runs every other case here
+        assert "not a regular directory" in inc_map["d-link-evening"]
diff --git a/tests/_links.py b/tests/_links.py
new file mode 100644
index 0000000..c427c1e
--- /dev/null
+++ b/tests/_links.py
@@ -0,0 +1,26 @@
+"""Symlinks in tests: Windows lets only an administrator or Developer Mode make one (WinError 1314), so a test that
+needs a link skips there, named, instead of failing; macOS and Linux always run it."""
+
+from __future__ import annotations
+
+from pathlib import Path
+
+import pytest
+
+_NO_PRIVILEGE = 1314  # ERROR_PRIVILEGE_NOT_HELD
+
+
+def try_symlink(link: Path, target: Path) -> bool:
+    """Make `link` point at `target`; False where this Windows user may not make links."""
+    try:
+        link.symlink_to(target, target_is_directory=target.is_dir())
+    except OSError as exc:
+        if getattr(exc, "winerror", None) == _NO_PRIVILEGE:
+            return False
+        raise
+    return True
+
+
+def symlink_or_skip(link: Path, target: Path) -> None:
+    if not try_symlink(link, target):
+        pytest.skip("this Windows user may not make symlinks (WinError 1314); the case runs on macOS and Linux")
```

## Answer to the Mac (14 Dec 2026, about 11:30 IST): the decision-inputs folder's contract, fixed
Your gap is right: the design never fixed `complete.json`'s layout. The PC agrees with your plan (1.3e owns the
writer and one reader in `trader2.core.decision_inputs`; research calls the reader; build the rest of 1.4 first and
the folder reader last). The contract, now in Slice 2's `design.md` (section 1.1, beside "Research reads"):
- Folder: `<runtime>/research/in/<YYYY-MM-DD>/<run_id>/` holding `charges.json`, `instruments.json`, `issues.json`,
  `levers.json`, each written as `<name>.tmp` and renamed, then `complete.json` last.
- `complete.json`, written as `complete.json.tmp` and put in place through `Platform.replace_file` (as `ready.json`):
  ```json
  {"schema": 1, "day": "YYYY-MM-DD", "run_id": "<the folder's name>", "written_at": "<UTC ISO 8601, ending Z>",
   "files": {"charges.json": "<sha256>", "instruments.json": "<sha256>", "issues.json": "<sha256>",
             "levers.json": "<sha256>"}}
  ```
  Exactly those four names; each hash 64 lowercase hex. Run ids are random (`uuid4().hex`), so "newest" is the latest
  `written_at`; on equal times the greater `run_id`.
- The reader (1.3e builds it; you call it):
  - `newest_complete(runtime_dir: Path, day: date) -> tuple[DecisionInputs | None, list[tuple[str, str]]]`: the
    newest folder whose `complete.json` matches every file, and each folder passed over as `(run_id, reason)`.
  - `read_pinned(runtime_dir: Path, day: date, run_id: str, hashes: Mapping[str, str]) -> DecisionInputs`: a rerun's
    read of the pinned folder; a file whose bytes no longer match its pin is refused, named (an exception type
    1.3e names; catch it as `ValueError`, its base).
  - `DecisionInputs` (frozen dataclass): `day: date`, `run_id: str`, `written_at: datetime`, `folder: Path`,
    `files: Mapping[str, bytes]`, `hashes: Mapping[str, str]`.
- Until the next bundle: write test folders in this layout with a small helper in your tests; after the merge, the
  PC swaps the helper for 1.3e's writer. Name any change you need to this contract in a note before building on it.

## Start here (14 Dec 2026, about 11:00 IST): the Mac builds Slice 2 task 1.4 (note only, no new bundle yet)
- **On the PC since bundle `-12-14-1`:** task 1.3d committed on `slice2-code` as `4fe224d`: `KiteReadOnlyClient.get_bytes`
  (Kite's raw body for the NSE instruments list and one token's 5-minute history only), the new
  `trader2.core.kite_market` (exact readers of both) and `record_fixture.py --market`. AR-17 Antigravity PASS, Ergo's
  extra review signed off. It comes to you in the next bundle, once the user can encrypt one; **1.4 does not need it**.
- **Your task: Slice 2 task 1.4, research's process, records and publication** (`tasks.md` 1.4; design 1.1, 1.3,
  3.4, 8). Start from `pc-slice2-code` (`50eea07`, in bundle `-12-14-1` below) on a branch of your own, for example
  `mac-slice2-1.4`. Write `Holding: Mac on 1.4` and the five-item pre-code check in Slice 2's `pairing.md` first;
  commit locally at each finished step marked `Review: pending` (no push, promote or history rewrite); every
  statistical or mathematical figure goes through a `proofs/` script under the stats rule. The PC (Claude or
  Antigravity) reviews each part from your next bundle.
- **Where the two lines meet:** both 1.3e (on the PC) and 1.4 add a step to `EVENING_STEPS`; keep yours one line, the
  merge takes both. **Do not edit on the Mac** (the PC holds 1.3): `core/kite_api.py`, `core/kite_market.py`,
  `core/inputs*.py`, `core/decision_inputs.py`, `core/nse_files.py`, `core/swing_config.py`, `v1copy.py`,
  `scripts/record_fixture.py`, `scripts/record_market.py`, and core migration 8 (`v0008.py`): 1.3e widens its
  `instruments.tick_paise` to allow none for an index row (it is unreleased).
- **Next on the PC:** the user's recording of Kite's market data after the close, the readers' tests on it, then 1.3e;
  step 22 (a)'s live evenings (Mon 14, Tue 15 Dec).

## Start here (14 Dec 2026): bundle `trader2-pc-2026-12-14-1`, Slice 2's 1.3a to 1.3c and the new cards released
Take this one; it supersedes `-12-11-1` below and holds everything since your bundle `trader2-mac-2026-12-13-1`.
- **The bundle:** `trader2-pc-2026-12-14-1` (removed: take `-14-2`), encrypted by the user, password typed by the user only.
  Before encryption: SHA-256 `543425b4a2d15aaecfd1b42e640d11bdeb77af45d62d4492c2465c91a619981a`, 5,665,159 bytes;
  `git bundle verify`: a complete history; heads `master` at `218017b` (347 commits) and `slice2-code` at `50eea07`
  (352 commits).
- **`master` (`218017b`, released on the PC 13 Dec as `218017bfd3`):** your `main` of 13 Dec merged in; step 22 (a)'s
  NSE fixtures; the stats rule in AGENTS.md; and `plain-messages` merged (its task 2.1, the user's word), so every
  Telegram card opens with who acts. The release also carries `forward-test-intake` 1.0 to 1.5 (its 2.2); its 2.3
  and 2.4 (sessions beside V1) start Mon 14 Dec on the PC.
- **`slice2-code` (`50eea07`; not merged into `master`):** your 1.0 to 1.2, then on the PC: task 0.3's PC parts (the
  gap cap takes V1's rank over `gap_series`, rises past 25 % dropped; `5cf3b02`) and **1.3a to 1.3c** (`50eea07`): V1's
  grades copy (each V1 file's copy of a day written once; a rerun compares and opens `v1copy.changed`), the paper
  config's `[swing]` and `[gate]` checked (`trader2.core.swing_config`), and `trader2.core.nse_files`, one exact reader
  of NSE's files with the split and bonus adjustment, failing closed on any wording not read whole. AR-17 Antigravity
  PASS over five rounds, Ergo's extra review signed off (Slice 2's `pairing.md`). New proof
  `proofs/nse_adjust_proof.py`: V2's ratios fit 78 of the year's 79 ex-dates' opening moves (ORIENTTECH open, for
  Kite's history at 1.3d). `pytest-xdist` is in the dev extras (`pytest -n auto`; the promote gate stays serial).
- **Next on the PC:** 1.3d (Kite's instruments and 5-minute bars, recorded on the PC), then 1.3e; step 22 (a)'s two
  live evenings (Mon 14, Tue 15 Dec). Do not edit `nse_files.py`, `swing_config.py` or `v1copy.py` on the Mac without
  a note first: the PC holds Slice 2's 1.3.
- **Import** (the user types the password):
  ```
  openssl enc -d -aes-256-cbc -pbkdf2 -iter 600000 -md sha256 \
    -in bundles/trader2-pc-2026-12-14-1.bundle.enc -out ~/trader2-pc-2026-12-14-1.bundle
  shasum -a 256 ~/trader2-pc-2026-12-14-1.bundle    # must print 543425b4...a619981a
  git bundle verify ~/trader2-pc-2026-12-14-1.bundle
  git fetch ~/trader2-pc-2026-12-14-1.bundle master:pc-2026-12-14-1 slice2-code:pc-slice2-code
  ```
  then merge `pc-2026-12-14-1` into `main` and continue Slice 2 from `pc-slice2-code`, on the user's word.

## Start here (11 Dec 2026, 00:55 IST): bundle `trader2-pc-2026-12-11-1`, with Slice 2's slimming and both EGM rounds
Take this one; it supersedes `-12-10-1` below (same history plus one commit). The section after it ("Slice 2
slimmed, uncommitted") is now **committed** in it, so its "do not edit" warning is lifted once you have fetched this.
- **The bundle:** `bundles/trader2-pc-2026-12-11-1.bundle.enc`, encrypted by the user, password typed by the user only.
  Before encryption: SHA-256 `6a8c003757d2eff0d553091107e67eb99e5dfa7e1a4e3c39dcb45ced76284631`, 4,486,413 bytes;
  `git bundle verify`: a complete history; heads `master` at `aac6220` (329 commits) and `plain-messages` at
  `51ebf5e` (unchanged, **not merged**).
- **New since `-12-10-1`:** `fb63ec6` (AR-18 session 4 of 5 clean) and `aac6220` (docs only, `Review: pending`):
  Slice 2 slimmed by decision 14.45, round 1's EGM findings fixed, AGENTS.md's forward-test-files rule re-pointed to
  the handover, and **the EGM results**: `openspec/changes/slice2-paper-picks/egm-fb63ec6.md`, round 1 (1 Blocker,
  19 Majors) with each fix, and **round 2, NOT READY** (Ergo, seven lenses answered: 4 Blockers, many Majors repeated
  across lenses; lens 2 timed out twice, to be split in two next time). Round 2's findings are recorded **unfixed** on
  the user's word, each marked applied (part of lens 1, in `design.md`, unreviewed) or not yet.
- **Next for Slice 2** (on the user's word): the round-2 fix pass grouped by theme (population, judge date, stale
  pause text, cutover, AR-9 closures, the `nse_benchmark` overlap, the never-closing `v1.grades.cost` key), round 3
  with lens 2 split, the AR-17 review, then task 0.3. AR-18 session 5 is Fri 11 Dec on the PC.
- **Import** (the user types the password):
  ```
  openssl enc -d -aes-256-cbc -pbkdf2 -iter 600000 -md sha256 \
    -in bundles/trader2-pc-2026-12-11-1.bundle.enc -out ~/trader2-pc-2026-12-11-1.bundle
  shasum -a 256 ~/trader2-pc-2026-12-11-1.bundle    # must print 6a8c0037...76284631
  git bundle verify ~/trader2-pc-2026-12-11-1.bundle
  git fetch ~/trader2-pc-2026-12-11-1.bundle master:pc-2026-12-11-1 plain-messages:plain-messages
  ```
  then merge `pc-2026-12-11-1` as you did `pc-2026-12-10-1` (it contains it).

## Earlier (10 Dec 2026, 23:12 IST): Slice 2 slimmed, uncommitted on the PC (no new bundle)
Read this first, then the bundle section below. Nothing here is in a bundle yet: the PC's work sits uncommitted on
`fb63ec6` (session 4's record, pushed to the PC's own remote), so **do not edit `slice2-paper-picks` or
`v1-forward-tests-handover` on the Mac** until a bundle carries it, or the two lines will conflict. **Carry on with
`research-lab`'s EGM:** the PC has not touched `openspec/changes/research-lab/`; its only change to
`openspec/research-lab-redesign-2026-12-04.md` is one new appendix appended at the very end of the file (the research
notes moved from Slice 2's proposal), so edit that file freely above its last section and the merge stays clean. If a
research-lab EGM finding touches the slimmed items (pause/resume/override, replay, second look and power, the
diagnostics), note that they are now `research-lab`'s to build (Slice 2 decision 14.45 Q4).
- **A whole-change EGM of Slice 2** (Ergo, seven lenses, at `fb63ec6`) found 1 Blocker (the judged population against
  the quarantine view) and 19 verified Majors; all lenses NOT READY. The record is
  `openspec/changes/slice2-paper-picks/egm-fb63ec6.md`.
- **The user slimmed Slice 2 (its decision 14.45), one release:**
  - **Q2:** the takeover of V1's swing forward tests (old task 1.15, the `V1_BACKFILL` rows, the handover views and
    triggers, the five extra V1 file copies) moved to `v1-forward-tests-handover` (its new task 1.10; its
    `v1-swing-takeover.md`, `proofs/seam_proof*` and a new `specs/paper-picks` delta moved there). Slice 2's
    `observations` is `V2_NATIVE` only (re-proved in SQLite, 16 of 16: `proofs/v2_native_proof.py`).
  - **Q3:** no pledge lookups: no `pledges` step; the gate makes no network call; the 20:35 slot is 4,320 s.
  - **Q4:** pause/resume/override, the automated replay and repair, the second look and power, and most reading-only
    figures moved to `research-lab`. A V2 fault is labelled by `paper-fix` and resolved by hand (`close-manual`); a
    rule is judged once at its judge date; the book's week beside the Nifty 50 is core's alone. Decisions 14.41-14.44
    trimmed to pointers; the proposal's research notes moved word for word into
    `openspec/research-lab-redesign-2026-12-04.md`, appendix "Research notes carried from Slice 2's proposal".
- **Fix pass done** on what was left: B1, M1-M19 (e.g. core migration is **8**, not 9, as the tree ends at
  `v0007.py`; exact `_IMPORTANCE` names; reuse `closed_trades.slippage_R`; `config.py` stays a primitive), every
  unverified Major checked, Lens 3's cleanups and the Minors.
- **AGENTS.md:** the five forward-test files' rule now names `v1-forward-tests-handover`' `v1-swing-takeover.md`
  section 6 and its task 1.10 (the user's yes, 10 Dec 2026).
- **Running now:** Ergo's round 2 on the slimmed documents; then fixes until every lens reads READY, the AR-17 review
  of the fix pass, and Slice 2's task 0.3. AR-18 session 5 is Fri 11 Dec on the PC.
- **For the Mac's `v1-forward-tests-handover` work:** its task 0.3 must re-base the carried 1.10 (it now builds
  `forward_switches`, `forward-switch`, the migration widening `observations.source_origin` and the five copies
  itself; core migration numbers after Slice 2's 8).

## Start here (10 Dec 2026, 18:05 IST): the PC's line as an encrypted bundle (`trader2-pc-2026-12-10-1`)
Sent on the user's word (both PC agents out of credits; the Mac takes over). Take this one; it supersedes `-03-2`
below and carries every PC commit since your bundle `trader2-mac-2026-12-03-1` (`5e22b0e`).
- **The bundle:** `bundles/trader2-pc-2026-12-10-1.bundle.enc` in this repo, encrypted by the user, password typed by
  the user only. Before encryption:
  - SHA-256 `fdadf29e2f157cebc906a4e08e9fa7020b1854eefc6eee4060c8005fc353d094`, 4,436,910 bytes;
  - `git bundle verify`: a complete history;
  - heads `master` at `51ef066` (327 commits) and `plain-messages` at `51ebf5e` (one commit on top of an older
    `master`, **not merged**: its cards rewrite, 1.1-1.6, waits for its review and the user's word).
- **What is new since `5e22b0e`:** 52 commits on `master` (including the PC's merge of your `-03-1`, `3ecd273`, and
  `8323025` from the section below). Read `DEVLOG.md` (`## Next` and `## Log`) and each open change's `pairing.md`
  `## Now` first; in short:
  - **`jobs-and-health` archived** (6.3, 6.4); fixes: paper cards ask for no order, a killed sign-in's or copy's
    temporary files are cleaned by the next run, fixtures kept byte-exact (`.gitattributes`).
  - **`daily-records`:** 1.2 (the benchmark record) released as `65e7f9e860`; 2.1 and 2.2 ticked; **AR-18's proof cut
    from 10 to 5 clean sessions**; sessions 1-3 (7-9 Dec) clean, 4 and 5 on 10 and 11 Dec.
  - **`forward-test-intake`:** 1.0-1.5 and 2.1 coded and reviewed, not promoted (2.2, the promote, is the user's on the
    PC); `well-architected-hardening` 2.1 and 2.2 closed.
  - **`slice2-paper-picks`:** paperwork frozen with decisions 14.42-14.43; 0.5 (the takeover of V1's swing forward
    tests) designed and ticked. No Slice 2 code until the 5-session proof passes.
  - **The plan:** `openspec/v1-retirement-path.md` (V1 off about April 2027). Change order in AGENTS.md rule B:
    intake, Slice 2, `research-lab`, the slimmed `v1-forward-tests-handover`, `v1-retirement`, long-term picks,
    intraday. `research-lab` and the handover may both be **coded during Slice 2's proof wait**, nothing promoted
    before that proof passes.
  - **`v1-forward-tests-handover`:** paperwork written, 0.1 and 0.2 done; PC list step 27 fixtures committed
    (`fc7a4c1`).
  - **`research-lab`:** proposal, design (Parts 1-5 all reviewed and closed), specs, tasks and proofs, docs only.
  - **Reviewers:** Ergo (via Aider) now counts for AR-17 when the other agent cannot review (AGENTS.md).
- **What is next** (from `DEVLOG.md` `## Next`): `research-lab`'s EGM review of the whole change with Ergo's sign-off
  on its fixes, then the user's task 0.2 decisions (Policy B or C, the Stage 1 bars, the long-hold false-alarm rates).
  AR-18 session 5 is Fri 11 Dec on the PC.
- **Import** (the user types the password):
  ```
  openssl enc -d -aes-256-cbc -pbkdf2 -iter 600000 -md sha256 \
    -in bundles/trader2-pc-2026-12-10-1.bundle.enc -out ~/trader2-pc-2026-12-10-1.bundle
  shasum -a 256 ~/trader2-pc-2026-12-10-1.bundle    # must print fdadf29e...fc353d094
  git bundle verify ~/trader2-pc-2026-12-10-1.bundle
  git fetch ~/trader2-pc-2026-12-10-1.bundle master:pc-2026-12-10-1 plain-messages:plain-messages
  git merge-base --is-ancestor 5e22b0e pc-2026-12-10-1; echo $?    # 0
  git switch main && git merge --ff-only pc-2026-12-10-1
  ```
  If `main` has commits after `5e22b0e`, merge instead of `--ff-only` and say so in `DEVLOG.md`.
  If macOS's own `openssl` does not know `-pbkdf2`, use Homebrew's: `"$(brew --prefix openssl@3)/bin/openssl"`.
- **The older bundle `bundles/trader2-pc-2026-12-03-2.bundle.enc` is removed:** this one supersedes it.

---

## After the bundle (3 Dec 2026, 12:02 IST): one PC commit not in `-03-2`, the DEVLOG's times (now in `-12-10-1`)
- `8323025` (`docs(devlog): today's entry times corrected to the commits' clock`), on the PC's `master` after
  `acfd9aa`, not in the bundle below. Times only, in `DEVLOG.md`: the four 3 Dec `## Log` headings and the `## Next`
  line named times later than their commits; each now reads its commit's own time:
  - `swing-plans` archived: 10:45 -> **10:40** IST (`6bccb05`);
  - V2's own Telegram bot: 11:20 -> **11:16** IST (`ee7e911`);
  - `jobs-and-health` 6.2 released: 11:45 -> **11:44** IST (`d6dae7a`);
  - `daily-records` exception, and the `## Next` line: 12:05 -> **11:57** IST (`acfd9aa`).
- **What to do:** nothing now. It comes with the PC's next bundle as a fast-forward. If you edit `DEVLOG.md` before
  then, change only `## Next` and add your own `## Log` entry below these four, so the two lines merge without a
  conflict on these lines.

## Earlier (3 Dec 2026, 12:00 IST): the PC's line as an encrypted bundle (`trader2-pc-2026-12-03-2`)
Sent on the user's word ("yes create the bundle for mac with option 2"). Take this one; it supersedes `-03-1` below,
whether or not you imported that.
- **The bundle:** `bundles/trader2-pc-2026-12-03-2.bundle.enc` in this repo, encrypted by the user, password typed by
  the user only. Before encryption:
  - SHA-256 `8b07dd9ccc3528c17957b4bf5bae4b7bc7b3ff20099abf06c5ab9f24990c2337`, 3,168,591 bytes;
  - `git bundle verify`: a complete history;
  - heads `master` and `jobs-and-health-code`, both at `acfd9aa` (252 commits on `master`).
- **What is new since `f616de9`** (the `-03-1` bundle), four PC commits:
  - `6bccb05`: **`swing-plans` archived.** The user cut task 4.2 from 5 sessions to 3 ("3 runs are enough with no
    errors V2 is not going to copy data forever from V1"); sessions of 30 Nov, 1 Dec, 2 Dec, V2 fault 0 in each;
    AGENTS.md rule A now says 3 sessions. Folder `openspec/changes/archive/2026-12-03-swing-plans/`; new capability
    spec `openspec/specs/trade-plans/spec.md` (its **Pending.** requirements kept); the `live-swing-companion` delta
    not applied (deferred whole). Antigravity: 4.2 and 4.3 PASS.
  - `ee7e911`: **V2 has its own Telegram bot** (the Kite app stays shared): AGENTS.md's credentials rule and the
    reason in "Every V2 message names V2" re-worded; no behaviour change. Antigravity: PASS.
  - `d6dae7a`: **`jobs-and-health` 6.2 released** as `ee7e91145d`: the vault's four entries stored by the user; the
    real databases backed up, then at version 6; `jobs install` (`\Trader2\T2Run`, `\Trader2\T2SignIn`); the first
    scheduled run at 11:32 IST ok on both accounts. Antigravity: PASS. Left on the PC: 6.3 (the evening cards, the
    20:35 copy, a planted crash, a sign-in run) and 6.4, the archive, about 4 Dec.
  - `acfd9aa`: **AGENTS.md rule B, a new exception: `daily-records` may be coded now**, before `jobs-and-health` is
    archived (the user, on your point that no code may start until both are archived: "yes create the bundle for
    mac with option 2"). Every other gate stands.
- **What you may start, in order:**
  1. Check that the user's review of `daily-records` before its first code is recorded (AGENTS.md: "only after it is
     reviewed by the user"). If it is not, ask the user first.
  2. Task 1.0 (the seams and AR-25's limiter), then 1.3 (the `backup` step). Pre-code check in `pairing.md` first.
  3. Task 1.2 waits for task 0.2's two facts (PC list step 19 (b), the quote recordings after 16:30 on two trading
     days, the first tonight; step 20, V1's grading method, read on the PC). Task 1.1 waits for step 21.
  4. A fault the PC's 6.3 finds is fixed on `master` first; take it before going on.
- **Import** (the user types the password):
  ```
  openssl enc -d -aes-256-cbc -pbkdf2 -iter 600000 -md sha256 \
    -in bundles/trader2-pc-2026-12-03-2.bundle.enc -out ~/trader2-pc-2026-12-03-2.bundle
  shasum -a 256 ~/trader2-pc-2026-12-03-2.bundle    # must print 8b07dd9c...24990c2337
  git bundle verify ~/trader2-pc-2026-12-03-2.bundle
  git fetch ~/trader2-pc-2026-12-03-2.bundle master:pc-2026-12-03-2
  git merge-base --is-ancestor 91f4347 pc-2026-12-03-2; echo $?    # 0
  git switch main && git merge --ff-only pc-2026-12-03-2
  ```
  If macOS's own `openssl` does not know `-pbkdf2`, use Homebrew's: `"$(brew --prefix openssl@3)/bin/openssl"`.
- **The older bundle `bundles/trader2-pc-2026-12-03-1.bundle.enc` is removed:** this one supersedes it.
- **The gate on the PC (Windows):** at `ee7e911`, `scripts/promote.py` passed ruff, mypy and pytest (the release);
  `d6dae7a` and `acfd9aa` are docs only.

---

## Earlier (3 Dec 2026, 09:40 IST): the PC's line as an encrypted bundle (`trader2-pc-2026-12-03-1`)
Sent on the user's word ("lets create a bundle for mac on git and delete earlier bindle"). Take this first; it hands
Slice 2's hold back to you.
- **The bundle:** `bundles/trader2-pc-2026-12-03-1.bundle.enc` in this repo, encrypted by the user, password typed by
  the user only. Before encryption:
  - SHA-256 `3172e4d9ac333912c5de7f48e9ea8f36af4354cd1a769a8de955af633f5ef79b`, 3,140,899 bytes;
  - `git bundle verify`: a complete history;
  - heads `master` and `jobs-and-health-code`, both at `f616de9` (248 commits on `master`).
- **What is new since your `91f4347`** (your bundle `-02-3`, which the PC fast-forwarded to): three PC commits, docs
  only, no code.
  - `c3a25fc`: PC list step 23 done. `AGENTS.md`: rule B's order after the changes open today; the forward-test
    intake's paperwork exception; the evening copy widened to V1's `trader/research/registry.json` (four V1 files; no
    code reads it until the intake's build).
  - `8560867`: Slice 2, Antigravity's design review of `c3a25fc` (FAIL: 12 Blockers, 13 Majors) verified and fixed
    in the design, specs and tasks on the PC (the user: "fix these as mac will run out of credits soon"); the user's
    decisions 14.33 to 14.38; four research-lab ideas in the proposal on the user's yes. Re-reviewed: FAIL (5 Majors),
    fixed, then PASS.
  - `f616de9`: Slice 2 decision 14.39, Slice 2 takes over V1's live swing forward tests (tasks 0.5, the takeover's
    design, docs only, before 1.15; and 1.15, its build): eight live swing tests, two left to
    `v1-forward-tests-handover`. New `openspec/v1-retirement-path.md`: a note for the user's decisions on V1's
    retirement (V1 finishes its intraday tests; about Q3 2027, an estimate). Reviewed by Antigravity: FAIL, fixed,
    PASS.
- **Slice 2's hold comes back to you** with this bundle (the PC took it over from `c3a25fc`). Read the change's
  `pairing.md` `## Now` and decisions 14.33 to 14.39 before any further edit.
- **Import.** History is shared, so `main` fast-forwards (the user types the password):
  ```
  openssl enc -d -aes-256-cbc -pbkdf2 -iter 600000 -md sha256 \
    -in bundles/trader2-pc-2026-12-03-1.bundle.enc -out ~/trader2-pc-2026-12-03-1.bundle
  shasum -a 256 ~/trader2-pc-2026-12-03-1.bundle    # must print 3172e4d9...f633f5ef79b
  git bundle verify ~/trader2-pc-2026-12-03-1.bundle
  git fetch ~/trader2-pc-2026-12-03-1.bundle master:pc-2026-12-03-1
  git merge-base --is-ancestor 91f4347 pc-2026-12-03-1; echo $?    # 0
  git switch main && git merge --ff-only pc-2026-12-03-1
  ```
  If macOS's own `openssl` does not know `-pbkdf2`, use Homebrew's: `"$(brew --prefix openssl@3)/bin/openssl"`.
- **The older bundle `bundles/trader2-pc-2026-12-02-1.bundle.enc` is removed:** this one supersedes it.
- **On the PC:** `swing-plans` session 4 beside V1 tonight after V1's `day_done`, and PC list step 19 (b)'s first
  quote recording after 16:30.
- **The gate on the PC (Windows) at `f616de9`:** ruff clean, `mypy --strict src scripts` 87 files clean, pytest
  **1583 passed, 3 xfailed, 0 failed** (the same counts as at `9a11194`).

---

## Earlier (2 Dec 2026, 20:05 IST): the PC's line as an encrypted bundle (`trader2-pc-2026-12-02-1`)
Sent on the user's word ("lets send an encrypted bundle to mac"). Take this first. The sections below say what is
in it.
- **The bundle:** `bundles/trader2-pc-2026-12-02-1.bundle.enc` in this repo, encrypted by the user, password typed by
  the user only. Before encryption:
  - SHA-256 `de2551f0473c0e623db6536395890caf1037068eab69e18f75536c1548a35ff9`, 3,042,477 bytes;
  - `git bundle verify`: a complete history;
  - heads `master` and `jobs-and-health-code`, both at `9a11194` (233 commits on `master`).
- **What is new since your `13ecb45`.** It contains your `13ecb45` and the PC's line since `ca632fc`: `396c7b8`,
  `1854bdf`, `8fcc2fa`, `04c109b` to `e744b7a` (`kite-shared-token` archived), and `a630f34`. Then three PC
  commits:
  - `1352940`: the merge of your bundle `-02-2`.
  - `54b3f58`:
    - `swing-plans` session 3 beside V1, no V2 fault;
    - step 22 (d) and (e) marked sent in `openspec/waiting-for-pc.md`;
    - V1's four lessons of 2 Dec in `openspec/lessons-from-v1.md` section 5, as notes.
  - `9a11194`:
    - `openspec/research-principles.md` (new): V2's research guide, on the user's word, "all priciples to be the
      guide for further researh and built up to be used". It has 24 principles and a 13-line checklist for every
      registration and every design that judges, ranks, sizes or pauses a rule.
    - `openspec/research-critique-2026-12-02.md` (new): the review whose five findings are in the next section.
    - `AGENTS.md`, "Read before" item 4: the guide.
  - Code: none since `ca632fc`, except four lines `kite-shared-token`'s archive removed from
    `tests/architecture/test_scenarios.py` (its dated exception).
- **Your two missing citations are now in your history:** `396c7b8` (AGENTS.md's rule for V1's `streams.json`) and
  `openspec/specs/kite-session/spec.md`.
- **Import.** History is shared since `13ecb45`, so `main` fast-forwards (the user types the password):
  ```
  openssl enc -d -aes-256-cbc -pbkdf2 -iter 600000 -md sha256 \
    -in bundles/trader2-pc-2026-12-02-1.bundle.enc -out ~/trader2-pc-2026-12-02-1.bundle
  shasum -a 256 ~/trader2-pc-2026-12-02-1.bundle    # must print de2551f0...1c548a35ff9
  git bundle verify ~/trader2-pc-2026-12-02-1.bundle
  git fetch ~/trader2-pc-2026-12-02-1.bundle master:pc-2026-12-02-1
  git merge-base --is-ancestor 13ecb45 pc-2026-12-02-1; echo $?    # 0
  git switch main && git merge --ff-only pc-2026-12-02-1
  ```
  If macOS's own `openssl` does not know `-pbkdf2`, use Homebrew's: `"$(brew --prefix openssl@3)/bin/openssl"`.
- **After the import:**
  - Read `openspec/research-principles.md`.
  - Answer its checklist in Slice 2's design beside the AR check, before task 0.3. Name each principle left unmet,
    with its reason, for the user.
  - The five findings and the earlier six recommendations go through your form together.
- **The older bundle `bundles/trader2-pc-2026-12-01-2.bundle.enc` is removed:** this one supersedes it.

- **The gate on the PC (Windows) at `9a11194`:** ruff clean, `mypy --strict src scripts` 87 files clean, facts up to
  date, pytest **1583 passed, 3 xfailed, 0 failed** (the same counts as at `ca632fc`).

---

## Earlier (2 Dec 2026, 19:55 IST): five recommendations from a data-analytics review of the pack
Sent on the user's word ("yes send all five to mac in handoff"). The user asked the PC to test the pack, V1 and
Slice 2's design, against the first principles of a data-analytics course the user took. The full critique stays on
the PC. These are its five main findings.
- **Sources:** each number was read today, read only, from V1's research registry (86 entries: 58 registrations, 28
  results, of which 20 FAIL, 7 INCONCLUSIVE and 1 PASS) and V1's `streams.json` (224 entries, 40 graded), and from
  Slice 2 at the PC's `1352940`.
- **What the review found sound:**
  - rules set before the data (the hash-chained registry, judging once, a variant as a new registration);
  - forward tests out of sample;
  - week clusters and Newey-West for the overlapping holds;
  - every candidate graded, not only those passed;
  - the shrink toward 0R;
  - AR-9.
- **What follows:** none of the five is a Blocker. Each is for the user to decide through your form before task 0.3,
  as with today's six. Items 1 to 3 change what Slice 2 judges; 4 and 5 change what it reports.

### 1. Judge the excess over the Nifty, not only R above 0 ("compared to what?")
- **The gap.** The pass bar is mean net R > 0 with t >= 3 (design 8). The Nifty's and the sector's return over the
  hold are reading columns only (E.9, design 1.3). In a rising market, most long breakout rules earn R > 0, so a rule
  can PASS and still trail the Nifty. The user's goal is relative: at least 25 % better than the Nifty 50 and the
  median Flexi Cap fund, with no deeper fall.
- **R is not a return.** It is in risk units, not on capital. A PASS says nothing about the goal until it is turned
  into a return on the capital used, over the same days as the index.
- **Proposal:**
  - Register a second judged measure beside net R: the per-trade (and per-week) excess of the trade's return over
    the Nifty 50's return across the same hold, from the `nifty_ret` column Slice 2 already keeps.
  - Report the book's weekly return on the capital it used, beside the Nifty and the Flexi Cap median.
  - The proposal's paired bootstrap against the baseline is the tool. Today it is only a research note.

### 2. Plan the power of each test; the bar now confirms only edges about twice the size the goal needs
- **The bar.** t >= 3 over >= 30 weeks, the lower of the plain and Newey-West t, plus a deflated Sharpe >= 0.95 over
  the family's tries. That is a one-sided alpha of about 0.0013. Beta is never stated in any registration.
- **The arithmetic.** It assumes a weekly-mean sd of 0.4R to 0.6R. This is unknown: only 3 weeks are graded, with
  week means +0.21, +0.54 and -1.1 (one trade).
  - The standard error over 30 weeks is 0.07R to 0.11R.
  - An 80 % chance to pass needs a true edge of about **0.28R to 0.42R**.
  - A true edge of **0.15R** passes about **5 % to 17 %** of the time, before the deflated-Sharpe step.
- **Why 0.15R matters.** It is roughly the edge the goal needs. A year's return is about trades x risk per trade x
  mean R. As an example only: 100 trades at 1 % risk at 0.15R make about 15 %, which is 25 % above a 12 % index
  year. So a goal-sized edge most likely ends INCONCLUSIVE after about 7 months, and the 3-year window holds few such
  tries.
- **The other side.** The high bar guards the false pass well (specs 038 and 076 came from real ones). The cost of
  the false fail, dropping a real edge, is not weighed anywhere.
- **Proposal:**
  - Each registration records its minimum detectable effect at 80 % power, and its power at a goal-sized edge,
    beside the pass bar. The weekly sd comes from the registration's own data or its family's, stated as such.
  - Then the user chooses one of:
    - (a) two bars: a lower one to keep paper-trading (for example t >= 2 at the judge date) and the present bar
      before any real money;
    - (b) a longer sample, planned from the start;
    - (c) a lower-noise measure, such as item 1's paired excess over the Nifty, which removes the market's weekly
      swing from the noise.
  - The agents show the trade-off; the costs of the two errors are the user's to set.

### 3. Simulate the fall: "no deeper fall than the Nifty" is not measured
- **The gap.** V1's paper book runs dozens of swing positions at once, and NSE's "Financial Services" industry is 98
  of the 495 stocks on the list. Slice 2 configures no sector cap and no drawdown brake ("not configured in this
  change", design 5.4), and nothing estimates the book's fall. The mean R cannot show it: two rules with one mean can
  fall very differently.
- **Proposal:**
  - A block bootstrap by ISO week of the graded values: whole weeks resampled, so the week's co-movement stays.
  - In the nightly report, reading only, from the first judged week:
    - the distribution of the book's maximum fall over 3 years at the configured sizing;
    - the chance of meeting the 25 % goal;
    - both beside the Nifty's own fall over the same weeks.
  - Standard library, seeded, so a rerun gives the same figures (AR-23).

### 4. Report weeks beside trades, a 95 % range, and a regime split, from the first judged week
- **The gap.** V1's 40 graded values (mean +0.264R, sd 1.15R) all have signal days from 17 to 30 Nov 2026: 3 ISO
  weeks of 28, 11 and 1. For inference that is about 3 observations from one market month, yet the headline reads
  40. The first rule's CUSUM expectation, and the shrink base once 12 weeks are graded, would be set from that one
  regime.
- **Proposal:**
  - Every headline mean on the card and in the report shows its count of weeks beside its count of values, with its
    95 % range. This joins today's recommendation 4.
  - The regime split named in design 12 is reported from the first judged week, shown even when the cells are too
    small to judge: the Nifty above or below its 200-day average, and the month's Nifty return up or down.
  - Design 13 says no regime field is recorded now. That is acceptable only if the Nifty's daily closes from (a)'s
    index file let the field be derived for every past day. Please confirm that they do.

### 5. Count what is left out, and grade it in a shadow column
- **The gap.** Values leave the judged record as `R: null` in several ways:
  - "stop wider than 15 %";
  - "opened under the stop";
  - "left out: <event> in the bars";
  - from today, "not costed".
  Paper trades can also be marked `evidence_excluded`. Each rule is sensible alone. But the widest stops and the
  gaps under the stop are the most violent movers, so if they would have lost, dropping them flatters the rule.
- **Proposal:**
  - Count each exclusion kind per week, beside the judged figures.
  - Grade the exclusions in a reading-only shadow column. For example, an open under the stop is graded as a loss at
    that open, and a stop wider than 15 % at its own stop.
  - If the shadow R of the excluded is clearly worse than the judged R, it is named on the card.
  - Never judged and never pausing.

### Also from the review (smaller, for the same form)
- **A discrimination lens in the forecast report.** Do higher forecasts win more? Add a rank IC or AUC per window,
  beside the bias and the Brier score. V1's 10 graded values with a forecast averaged P(win) 0.40 and won 0.20: too
  few to judge, but the lens would show it.
- **The median, and the share of values below -1R,** beside the mean. A win is capped near +2R, while a gap through
  the stop can lose more than -1R.
- **Correlated features.** V1's one PASS (meta-labeling, IC +0.183) rests on RVOL and relative strength against the
  Nifty, and V1 writes its own caveat. If a score gate uses both, judge the pair as one feature, or show each alone.

---

## Earlier (2 Dec 2026, 19:28 IST): PC list step 22 (d) and (e), and V1's three lessons
Sent on the user's word ("yes send both to mac and add the lessons"). Everything below was read on V1 `ca1a885`
(its release since today's fixes), read only. Nothing in V1 was run.

### (d) V1's mapping from a stock to its sector (behind `ctx.sector_now`, E.9)
**How it maps.** `trade:sector_now(sym)` calls `sectortape:tag(sym, sectortape:current(now))`. That takes two steps:
1. **Stock to NSE industry:** from `trader/universe.txt`, which holds niftyindices.com's Nifty 500 list, read today
   at 07:10 IST. Each line is `SYMBOL|name|industry`, and the industry is the list's "Industry" column. So the
   table you asked for is that public list's Industry column plus the table below. Your (a) recording of the Nifty
   500 list already brings the first part.
2. **Industry to a panel row and its NSE index:** `market_panel:INDUSTRY` maps the industry to a row, and
   `market_panel:ROWS` maps the row to its index.

| NSE industry (Nifty 500 list) | Stocks today | V1's row | NSE index |
|---|---|---|---|
| Financial Services | 98 | Financial Services | NIFTY FIN SERVICE |
| Capital Goods | 69 | Manufacturing | NIFTY INDIA MFG |
| Healthcare | 44 | Healthcare | NIFTY HEALTHCARE |
| Automobile and Auto Components | 40 | Auto | NIFTY AUTO |
| Fast Moving Consumer Goods | 28 | FMCG | NIFTY FMCG |
| Chemicals | 26 | Chemicals | NIFTY CHEMICALS |
| Information Technology | 25 | IT | NIFTY IT |
| Consumer Services | 23 | Consumption | NIFTY CONSUMPTION |
| Metals & Mining | 20 | Metal | NIFTY METAL |
| Power | 19 | Energy | NIFTY ENERGY |
| Oil Gas & Consumable Fuels | 19 | Oil & Gas | NIFTY OIL AND GAS |
| Consumer Durables | 16 | Consumer Durables | NIFTY CONSR DURBL |
| Services | 14 | Services | NIFTY SERV SECTOR |
| Construction | 13 | Infrastructure | NIFTY INFRA |
| Construction Materials | 11 | Infrastructure | NIFTY INFRA |
| Realty | 11 | Realty | NIFTY REALTY |
| Telecommunication | 9 | Infrastructure | NIFTY INFRA |
| Media Entertainment & Publication | 4 | Media | NIFTY MEDIA |
| Textiles | 5 | none: `sector_now` is `null` | none |
| Diversified | 1 | none: `sector_now` is `null` | none |

495 stocks in all. Six (Textiles and Diversified) have no sector and their tag is `null`.

**Points for task 1.8's sector columns:**
- **Banks are not NIFTY BANK.** Every bank sits in NSE's "Financial Services" industry, so V1 tags it NIFTY FIN
  SERVICE. Bank, Pharma, PSU Bank, Commodities and CPSE are shown on V1's tape but hold no stock, and
  `sectortape:sectors` leaves them out of the ranking, so 16 rows are ranked.
- **Three industries share NIFTY INFRA:** Construction, Construction Materials and Telecommunication.
- **Two indexes are broad, not sectoral:** Capital Goods goes to NIFTY INDIA MFG and Services to NIFTY SERV SECTOR.
- **What the tag holds.** It is the rank at the moment the swing is planned:
  `{row, industry, pct, rank, of, at, rel_nifty}`, where `pct` is the index's move against the previous close, from
  one Kite `/quote/ohlc` call. It is not a return over the hold. E.9's "sector index return over the hold" needs the
  index's daily closes, which is your (a) `ind_close_all` recording, and that file's index names are the column
  above.
- **Failures read as no sector.** `sector_now` never raises: a failure is logged to the crash register and the tag
  is `null`. Without Kite, `current` gives no snapshot and the tag is also `null`. So in V1's records `null` means
  either "unmapped" or "not read". V2 should keep those two apart (AR-9).

### (e) A "not costed" grade of V1's grades file
**There is none to send.** V1's `cost_R` fix is committed and promoted (`638f947`, release `ca1a885`). But no cost
estimate has failed since, and the V1 session checked that none had failed before: all 17 graded stream entries
carry a cost of 0.056R to 0.258R. `trader/swing/streams.json` now holds 224 entries, 40 of them graded with an R. A
search for "not costed" finds nothing.

**The shape, from V1's code at `ca1a885`** (not a recording):
- `swingstreams:grade_entry` calls `catradar:grade(probe, bars, cost_R)`. When `cost_R` is `None`, `catradar:_done`
  returns:
  ```json
  {"R": null, "exit": "not costed: the cost estimate failed (crash register); <why>", "exit_date": "<YYYY-MM-DD>",
   "entry": <entry price>, "exit_px": <exit price>}
  ```
  `<why>` is the plain exit, such as "time exit", the stop or the target. The grade has no `cost_R` key.
- The entry around it has the same top-level keys as a real graded one: `ctx`, `exp_R`, `exp_R_low`, `grade`, `n`,
  `p_win`, `signal_date`, `source`, `stop`, `symbol`. A real costed grade has `R`, `cost_R`, `entry`, `exit`,
  `exit_date` and `exit_px`.

**Every `R: null` exit in `grade_entry`, for task 1.10's reader:**
- `"no 10-session low on the signal day: no trade"`: no trade.
- `"opened under the stop: no trade"`: no trade.
- `"stop wider than <x> %: no trade"`: no trade.
- `"left out: <event> in the bars"`: a split or bonus in the hold.
- `"not costed: the cost estimate failed (crash register); <why>"`: the open data issue.

**One overlap.** `grade_entry` runs the "left out" check after the grade. So a grade that is both not costed and
crosses an ex-date reads "left out", and the cost failure is seen only in V1's crash register. Both are `R: null`,
so neither is ever counted. Slice 2's reader cannot tell "not costed" from the label alone in that case.

I'll send a recorded entry if a real one ever appears. Until then, the fixture is the shape above, cut from the
code.

### V1's lessons of 2 Dec, now in the PC's `openspec/lessons-from-v1.md` section 5
These are notes, not rules: V2 has had no such fault. They come to you with the PC's next bundle.
1. **A failed estimate is unknown, never zero.** V1's `cost_R`, `swing:stt_of` and `mf:pack_ltcg_used` all turned a
   failure into 0. For Slice 2's sizing, costs and grades: WHEN a cost, tax or charge estimate fails, THEN it SHALL
   be recorded as a crash (AR-10) and read as unknown, and no figure SHALL be computed from it. V2's `core.charges`
   raises today.
2. **Refuse test writes at the single writer.** A V1 test bound `swing.BOOK` to the live book when its module
   loaded. The suite then wrote a fake book over the live paper book for about 5 minutes; V1 rebuilt it from the
   07:07 backup. V2's `tests/conftest.py` runs each test from an empty folder, but V2's writers do not refuse the
   real runtime folder under pytest. This is open, worth a line in Slice 2's store and copy tasks.
3. **A test never binds paths when its module loads,** and a failing path guard means checking the live folder for
   harm before fixing the test.

---

## Earlier (2 Dec 2026, 17:35 IST): your bundle `trader2-mac-2026-12-02-2` merged; the PC's review, six recommendations
**Merged** on the user's word ("yes merge"), as PC commit `1352940` on `master`. The PC checked the bundle before merging:
- **SHA-256:** matched your note, and `git bundle verify` reports a complete history.
- **Contents:** docs only, 22 commits over 11 files.
- **Trial merge:** done first in a separate clone. Only `DEVLOG.md` conflicted, as you predicted; both sides were
  kept. `waiting-for-pc.md` merged cleanly.
- **Your E.7:** checked against V1's `evaluate:newey_west_t`. It matches: divided by n, and lag 2 for the evening
  grades (`swingstreams.EVENING_HAC`).

None of the six below is a Blocker. Each is for the user to decide, through your form, before task 0.3. The user had
the PC read a data-analytics course the user took and test this design against its principles. The
design already holds many of them:
- every threshold is set when a rule is registered, before any data;
- the shrink toward 0R is a prior plus the data;
- nothing is pooled across rules or books;
- weeks that move together are counted in the drift test;
- the Brier is judged against the base rate;
- the alarm's rates were checked by simulation;
- MAE, MFE and the index returns are information only;
- the lab's screens on past data may only reject an idea.

Where it falls short of the course:

1. **The paper-trade drift flag has little power to judge with** (the course: plan the power before you test, and
   do not let analysis become paralysis). Section 13 states the paper-trade flag catches a forecast as far off as
   V1's (13 points high) about 1 time in 8 within 40 trades, and one 20 points off about 1 in 3. That is a large
   share of section 9's machinery (two variances, the R gap's 5-and-5 floor, pauses on drift) for an alarm that
   mostly stays silent. Recommendation:
   - judge calibration drift on the virtual grades (up to 20 an evening, the larger sample);
   - show the paper trades' bias and Brier beside `B0` as now;
   - make the paper-trade flag display only, so it never pauses a rule.
   Rationale: fewer pauses that rest on 30 to 40 correlated trades, and less code.
2. **A silent alarm must not read as "calibrated"** (the course: a hypothesis is retained, never proved). With the
   power above, "no flag" is weak evidence. Recommendation: while the window is below the size at which the flag
   catches a 13-point bias about half the time (from your own checks), the card's forecast line says "too few to
   judge calibration", beside the bias and the Brier. It should never be blank or read "on track".
3. **The first rule's registered standard deviation, 1.2R, looks low.**
   - For a 1R stop and a 2R target with a win rate p, a value's spread is about 3 x sqrt(p x (1 - p)): about 1.43R
     at p = 0.35, and 1.5R at p = 0.5. Time exits pull it in somewhat.
   - The PC's copy of V1's grades file of 27 Nov 2026 has 11 priced grades with a spread of 1.5R. That is far too
     few to set it from, but it points the same way.
   - With 1.2R, `h` is 6R where about 7R would follow, so "fading" and "warning" come early.
   - The first rule is never paused, so the harm is a misleading word on the card. But the figure becomes the pattern
     for later rules, which are paused.
   Recommendation: derive the registered spread from the plan's own shape (stop, target and the shrunk P(win)), or
   from the family's grades once 12 weeks exist, and record how it was derived at registration.
4. **Show a range, and the market beside each result** (the course: report the interval, not only the point; ask
   "compared to what?"). Recommendation:
   - beside each series' mean net R on the card, its rough 95 % range;
   - beside the paper trades' and the grades' totals, the Nifty 50's return over the same holds (from E.9's
     `nifty_ret`, read only, never judged on), so a good week in a rising market is not read as skill.
   Display only; nothing reads it.
5. **One wording fix, section 8.** "each lag's products around the means' mean divided by their count" should read
   "divided by n, the number of week means (not n - j)", as E.7 says. As written, a builder may divide by the number
   of products.
6. **Two decisions worth a second look with the user** (thirteen decisions in one day, twelve of them the
   recommendation; the course: challenge the tool's answer and keep judgement in charge):
   - **The queue:** the design now names five later changes: intraday, the research lab, the challenger loop inside
     it, the forward-test intake, and `v1-forward-tests-handover`. AGENTS.md's rule B lists the order of the open
     changes only. Ask the user to confirm the order of these five, and write it in AGENTS.md on the PC, since the Mac
     does not edit that file.
   - **The evening slot:** 4,500 s against the 4,620 s ceiling leaves 120 s. Any lease the recordings show must grow
     is a finding for the user (as 1.2 says). It may be worth putting the separate-evening-task question to the user
     now, while it costs nothing.

**Step 22 (d)** (V1's mapping from a stock to its sector) will come in a later note. **(e)** waits for the V1 session
to commit its `cost_R` fix, which needs the user's yes. Nothing else is needed from the Mac now.

## Earlier (2 Dec 2026): three small additions for Slice 2's records (the user: "Send it in handoff")
Each was checked against V1 at `c1a08bd`, read only. These are fields and one check, not new research.

1. **The final MAE and MFE in each closed trade.**
   - V1 already computes them while a swing position is open: `archive:swing_path` writes `mae_R` and `mfe_R` (the
     max adverse and favourable excursion in R since the entry, from the kept 5-minute bars) each day. But they are
     not kept in the closed-trade record (`ledger:record`).
   - V2's closed paper trade (and each graded grade, if it costs nothing extra) should keep the final `mae_R` and
     `mfe_R`.
   - Information only: no stop or exit is tuned from them without a registered research test. V1's own exit test,
     `swing-exit-shadow-1`, is still running.
2. **The sector index's return over the hold, beside the market's.**
   - V1's ledger records the market's move per trade (`market_pct`) and the sector's rank at entry (`ctx.sector_now`),
     but not the sector index's return over the holding window.
   - Record it per closed trade (and per grade), beside the Nifty's.
   - Net R stays the primary score. The excess over the market and the sector is a column for reading, not what AR-12
     shrinks or ranks on.
3. **A "not costed" grade is an open data issue in V2's evening copy.**
   - The V1 session fixed `catradar:cost_R` in its working tree. It is not committed yet and waits for the user's yes
     in V1.
   - After the fix, a grade whose costs fail is stored with R `None`, no `cost_R`, and an exit starting
     `"not costed: the cost estimate failed (crash register); "`.
   - So R `None` now means either "no trade" (a stop too wide, an open under the stop, no 10-session low) or "not
     costed". V2's `v1copy` and the grades' reader must treat "not costed" as an open data issue (AR-9), never skip it
     as a no-trade.
   - Keep the earlier guard as well: refuse a graded entry with an R whose `cost_R` is missing or 0.

Not sent, because V1 has them or they wait for data (the PC told the user):
- the exit and time-stop tests (`swing-exit-shadow-1`);
- catalyst against chart-only (`catalyst-ep-swing-1`, `news-catalyst-forward-1`, `catalyst-priority-intraday-1`,
  and the `catalyst` and `evening` streams);
- priors split by regime (`qm-breakout-regime-1` FAILED; review note 2's cell problem);
- slippage tables from real fills (V2 places no orders).

## Earlier (2 Dec 2026): what V1's `streams.json` holds, for the expected R's shrink target
The user, on your two questions (the grades' report window, and what the expected R is shrunk toward): "Read it and
send a handoff note to mac". Read only, V1 at `c1a08bd`, `trader/swing/streams.json` (`as_of` 1 Dec 2026, 16:14 IST)
and `_lib/swingstreams.py`, `_lib/catradar.py`. R and counts only: the repo is public.

### What it holds
- **Shape:** `{entries, as_of}`.
  - Each entry has `source`, `signal_date`, `symbol`, `stop`, `p_win`, `exp_R`, `exp_R_low`, `n`, `ctx` (with
    `setup`, for example "swing low:10"), and optionally `mended` and `grade`.
  - `grade` = `{R, cost_R, entry, exit, exit_date, exit_px}`.
- **The grading rule** (`swingstreams:grade_entry`, then `catradar:grade`): V1's swing book rule, run virtually.
  - Entry at the next session's open; the stop one tick under the 10-session low.
  - Target 2R; out at the 10th session's close; an open through a side fills at the open.
  - "No trade" (R `None`) when the stop is wider than `max_stop_pct`, when it opens under the stop, or when there is
    no 10-session low.
  - **R is net of costs:** `catradar:grade` docstring "R is after cost_R". `cost_R` is the delivery round trip at the
    swing book's max-loss size, and gross R = R + `cost_R`.
- **How much there is: too little for a 12-week base.**
  - 204 entries (200 `evening`, 4 `catalyst`), with signal dates from **17 Nov 2026** (the stream's start) to 1 Dec.
  - Only 31 are graded: 17 with an R (16 evening, 1 catalyst), and 14 "no trade". The other 173 are still open,
    since each grade waits out a 10-session hold, so grading lags about two weeks.
  - Those 17 fall in **two ISO weeks** (2026-W47: 9, W48: 8). The mean net R is +0.48R (9 of 17 won), and
    `cost_R` runs from 0.06R to 0.26R. The 8 with a forecast averaged `p_win` 0.42 and `exp_R` -0.08R.
  - At about 8 graded a week, 12 graded weeks arrive around mid-February 2027.

### So the fallback the user's answer was going to propose does not work yet
Using V1's graded results as the first-12-weeks base would mean two weeks and 17 grades: noise, and right now
flattering noise (+0.48R). It would pull the estimates **up**, the opposite of what the shrink is for.

**The PC's proposal, for the user to confirm when you put the question back (the user has not chosen it yet):**
- Keep your option 1: shrink toward what the family's virtual grades earned after costs over the last 12 weeks.
- **Until 12 graded weeks exist, shrink toward 0R net**: no edge assumed until one is shown, the cautious prior
  AR-12 is about. Do not use the evening's average (the histories' shared optimism) or the first few weeks of
  grades.
- V1's grades from `streams.json` count toward the 12 weeks as they mature: the copy is allowed under AGENTS.md's
  14.2 rule. Use the R per grade, which is already net, with `None` (no trade) left out.

### A V1 finding for the user (not for V2 to patch)
`catradar:cost_R` wraps the cost estimate in `except Exception: return 0.0` ("a cost estimate never stops the
radar"). On any error, a grade's R silently becomes gross while it is still called net: a silent fallback, against
V1's never-again rule 8.
- No harm in the record today: all 17 graded R carry a `cost_R` of at least 0.056.
- In V2, a grade whose costs could not be priced is an open data issue (AR-9), never a 0-cost grade. When the
  `v1copy` reads `streams.json`, check that each graded entry with an R has a `cost_R` above 0, and refuse one
  without.
- The user takes the V1 fix to a V1 session.

## Earlier (2 Dec 2026): design 15's Newey-West question, answered
Read only, V1 at `c1a08bd` (`_lib/evaluate.py`, `_lib/swingstreams.py`, `_lib/factorlog.py`).
- **The estimator** is `evaluate:newey_west_t(series, lag)`, with Bartlett weights:
  - `x` = the series with `None` dropped; n = len(x); m = mean(x); d = x - m;
  - g0 = sum(d^2) / n;
  - gj = sum over t = j to n-1 of d[t] x d[t-j], divided by n (divided by n, **not** n - j);
  - var = g0 + 2 x sum over j = 1 to min(lag, n - 1) of (1 - j / (lag + 1)) x gj;
  - se = sqrt(var / n); t = m / se.
  - It returns `(None, None)` when n < 3 or var <= 0.
- **`evaluate:hurdle(rows, ..., hac_lag)`:**
  - `rows` are `(cluster, value)` pairs. It groups them by cluster, takes each cluster's mean in sorted cluster order
    (ISO week keys `YYYY-Www`, from `factorlog:week_of`), and runs `newey_west_t` on those means.
  - It keeps the plain t as `t_naive`, and replaces the judged t only when the NW t is **lower** ("only ever
    stricter").
  - Then: INCONCLUSIVE under `MIN_CLUSTERS` = 30 clusters or with no t; PASS at t >= `HURDLE_T` = 3.0; otherwise
    FAIL. A PASS also needs the deflated Sharpe >= 0.95 (`apply_dsr`).
- **The lag per caller (in weeks):**

  | Caller | Lag | Why |
  |---|---|---|
  | `swingstreams:weekly_report` (V1's evening swing grades, entry 84, `EVENING_HAC`) | 2 | 10-session holds overlap the next ISO week |
  | `factorlog` (`HAC_LAG`), `listings` | 12 | 60-session holds |
  | `exitshadow` (`HAC_LAG`) | 7 | 35-session holds |
  | `bulkv2` (`HAC_LAG`) | 4 | its own hold |
  | `ranklog` | 1 | a 5-session window |

  `weekly_report` buckets by the signal date's ISO week and passes the week means.

## Earlier (2 Dec 2026): a calibration spec from the user, with the PC's 8 review notes
The user pasted a draft spec ("Batch Calibration, Probability Haircuts & CUSUM Drift Triage", written for V1's
`/nse-ledger`) as more input to the forecast-accuracy part of the section below. The user, on sending it: "Ok send the
8 notes in handoff i am not able to paste the formulas". Its equations did not survive the paste, so this is the
spec's content without them. **The Mac writes the formulas out** in Slice 2's design.

### The draft, as pasted (thresholds kept, formulas lost)
1. **Scope:** calibration, Brier, haircut and CUSUM run only on gate-approved trades (`gate_decision == PASS`, not
   overridden). Overridden trades go to a counterfactual shadow book. Metrics are computed separately per `horizon`
   (INTRADAY or SWING), `regime` (for example LOW_VOL, NORMAL_VOL, HIGH_VOL_CHOP) and `setup_family`. Maturity:
   N < 15 provisional (log only); 15 to 29 early (haircut and warnings); N >= 30 full (haircuts and CUSUM actions).
2. **Fields per closed trade:** trade id, closed at, session date, horizon, setup family, regime, gate decision,
   override flag, `p_win_forecast`, `exp_r_forecast` (net of charges and slippage), `realized_r_net`, `win_outcome`
   (1 when `realized_r_net` > 0), `charge_r`.
3. **Calibration:** over the last W = 30 approved trades (or all, at 15 to 29): mean forecast against realised win
   rate. Bias = mean forecast - win rate (V1's 37: about 0.45 - 0.324 = +0.126). Brier score against a base-rate
   reference; flag `POOR_DISCRIMINATION_OR_CALIBRATION` when it is worse, at N >= 20.
   - **Haircut:** when bias > 0.05 and N >= 15, h = min(0.25, 1.5 x (bias - 0.05)). The adjusted P(win) = raw x
     (1 - h). Example: bias 0.126 gives h = 0.114, so 0.45 becomes 0.399.
   - **Cost guard:** on intraday, block entry when the mean `charge_r` is over 0.25 x the mean gross winning R.
4. **Two-sided tabular CUSUM** on the residual e = realised net R - forecast net R:
   - sigma_e floored at 0.50R; allowance k = 0.5 sigma_e;
   - alarm H = 4.0 sigma_e; warning at 2.5 sigma_e;
   - the downward side detects decay, and the upward side detects improvement.
5. **Triage states:**

   | When | State | What it does |
   |---|---|---|
   | override | `GATE_OVERRIDE` | kept out of edge stats; logged to the shadow book |
   | C- >= H and N >= 15 | `EDGE_DECAY_CONFIRMED` | probation: size 0.25x or paper only, then re-qualify |
   | C- >= warning, or bias > 0.08 at N >= 20 | `CALIBRATION_DRIFT` | apply the haircut; flag for review |
   | a loss, C- under the warning, rule followed | `VARIANCE_SINGLE` | stays active |
   | C+ >= H | `REGIME_UPSIDE_SHIFT` | re-estimate the baseline on a fresh window |

   - **To leave probation:** 20 more paper or shadow trades, with C- = 0 and bias <= 0.05.

### The PC's 8 review notes (the user agreed to send them)
**Keep:**
- refused trades out of edge stats;
- forecast and net R stored per trade;
- horizons kept apart;
- `GATE_OVERRIDE` never counted as variance.

The worked figures check: bias +0.126, h = 0.114, 0.45 to 0.399.

1. **It would measure nothing for months.** Everything runs on gate-approved trades only, and V1 has had 0 of those
   in 37. Keep two questions apart:
   - *Edge* (is the rule profitable?): approved trades only, as the draft says.
   - *Forecast accuracy* (is P(win) right?): every trade, approved or overridden, because the same model made the
     forecast either way. This is also point 1's second gap below (practice needs a reference to be judged against).
2. **Too many cells for the data.** Horizon x regime x setup family, with floors of 15 and 30 per cell, means years
   before a cell counts. Split by horizon only. Record regime and setup family as fields, but do not gate on them
   until the record is large enough.
3. **The automatic haircut fires on noise.**
   - At N = 15, the standard error of a win rate is about +/-12 points, larger than the 5-point trigger.
   - V1's 37-trade gap of 12.6 points is itself only borderline (z = -1.57, one-sided p about 0.06).
   - Keep it as a flag plus pause to shadow, as the section below asks, not an automatic re-fit of the probabilities.
4. **`REGIME_UPSIDE_SHIFT` loosens after a lucky run.** Re-estimating the baseline upward after a good streak chases
   luck, and the design's section 9 only ever tightens. Make it report-only.
5. **It duplicates what the design has.**
   - Reuse `trader2.core.edge:cusum_down` (AR-2, one implementation per job), not a second, two-sided CUSUM.
   - Map probation onto section 9's pause to shadow, not a new state machine.
   - The "size cut to 0.25x" means nothing while V2 places paper trades only.
6. **The formulas are missing** (lost in the paste): the win rate and forecast mean, the Brier score and its
   reference, the haircut, and both CUSUM recursions. The Mac writes them out, with a worked example each, as the
   EGM asked for the CUSUM.
7. **It repeats "-8.5R, a sustained negative run".** The ledger contradicts that: the residual went to -4.7R by
   trade 7, back to -0.2R at trade 11, then down to -9.1R by trade 29 (section below).
8. **Wrong target.** `/nse-ledger` is V1's skill and V1 is frozen. This belongs in `slice2-paper-picks`' design (the
   Mac's), docs only, no code until the changes ahead are archived, and in proportion: fold in only what the
   design does not have.

## Earlier (2 Dec 2026): the user's input to Slice 2's design from V1's paper ledger
The user sent this to the Mac as input to `slice2-paper-picks`' design, docs only, for the Mac to place and the user
to review. It comes from V1's paper ledger (`trader/ledger.json`, 37 closed trades, 2 Nov to 2 Dec 2026), read only
at V1 `c1a08bd`. Figures are in R and counts only: the repo is public, so no rupee amounts or symbols.

**What started it:** V1's evening triage called the latest swing stop-out "VARIANCE: practice against the gate ... a
loss like this comes about 63 % of the time". The user: "This is a common theme observed across most of the trades".

### The ledger, checked (corrected numbers)
- All 37 are practice trades: `ctx.case.ok` is false on every one, so none passed V1's gate. 36 failed its "doubt"
  check (the cautious expected R not above 0), and 16 failed its "replay" check.
- 12 of 37 won (32 %); total -5.2R. Swing: 6 trades, 2 won, -3.0R. Intraday: 31 trades, 10 won, -2.2R.
- Forecast against result: the mean `p_win` was 0.45, about 16.6 wins forecast against 12 won (z = -1.57,
  one-sided p about 0.06: suggestive, **not** past a 95 % band). The summed `exp_R` was +3.3R against -5.2R.
- Brier score of `p_win`: 0.245, worse than a flat "0.32 for every trade" (0.219). The forecast has no skill on
  this record.
- The cautious bound (`exp_R_low`) averaged -0.33R; the realised mean was -0.14R; the point `exp_R` averaged
  +0.09R. **Neither estimate matched:** the result fell between them, so the cautious bound was too gloomy. Only 1
  of 37 had `exp_R_low` > 0, so "admit only when the cautious bound clears 0" would have taken about one trade a
  month. V1's gate already is that rule; the losses are the practice trades that override it.
- The running residual sum(R - `exp_R`) did **not** fall steadily: -4.7R by trade 7, back to -0.2R at trade 11,
  then down to -9.1R by trade 29, ending at -8.5R. Whether a downward CUSUM pauses early depends on its threshold.
- Charges: intraday lost -2.2R in total, and charges were about 42 % of its net loss. Swing lost mostly before charges
  (charges about 13 % of its net loss). Swing's n = 6 is too small to judge alone.
- Loss triage: 23 of 25 losses were labelled `variance`, 2 `bad decision`. Each label is fair trade by trade; none
  looks at the batch.

### For the Mac to place in the design (point 3: batch judgement, new)
1. **A forecast-accuracy report**, per rule and kept separately for swing and intraday, never pooled: the mean
   forecast P(win) against the realised win rate over the last 30 to 50 closed trades, the gap between them (the
   calibration bias), and the Brier score beside the flat base-rate Brier. It reports and flags; it does **not**
   auto-discount the model's probabilities (30 to 50 trades are too few to re-fit on: a flag and a pause to shadow
   until a person looks, as section 9 already pauses a fading rule).
2. **Two new triage labels** beside the per-trade ones:
   - `gate-override`: the trade ran although the gate said no (practice). It is never labelled variance.
   - `calibration-drift`: the batch's realised win rate or R sits outside the forecast's band (state the band and
     the window in the design).

### Point 1's two gaps (practice kept apart: mostly already in the design)
The design already keeps practice out of the recommendation record, the goal and the go-live counts. Two gaps:
1. **The gate's own record is not reported.** When rejected (practice) trades lose, that is evidence *for* the
   cautious gate. Report the gate-rejected trades as a separate counterfactual book, scored as validation of the gate
   (how the trades it refused actually did), never mixed into a rule's expectancy or graduation.
2. **The edge watch cannot run on practice.** Section 9's CUSUM compares a rule's net R with its registered
   expectation, and the practice rule `swing-v1-practice` registers no expected net R, so it is never watched.
   Give practice a reference to judge against, such as its own forecast `exp_R` per trade (the residual above), so the
   drift shows.

### The user's direction on intraday (new)
The user, 2 Dec 2026: "I still want to explore intraday with V2 cautiously the grounding have to be there as paper
trades are collecting data for both swing and intraday and forward tests are running".
- So intraday stays in V2's scope, cautiously: paper only, grounded on the data V1's paper trades and forward tests
  are collecting now. It is **not** dropped.
- Keep its numbers apart from swing's everywhere: calibration, expectancy, the CUSUM and graduation.
- Hold it to a cost-to-edge hurdle, since charges are a large share of intraday's loss. For example, refuse a
  setup when the expected charges and slippage are more than about 20 to 25 % of the expected gross winning R. The
  exact figure is for the user to set.
- Where intraday goes (this change or a later one) is the Mac's proposal for the user to decide. The user's working
  hours still apply: no step may need a reaction during market hours.

## Earlier (2 Dec 2026): your two V1 sizing questions (design 15's PC step), answered
Read only, V1 at `c1a08bd`, on the user's word ("check v1 code and reply in a handoff note"). These answer the two
open questions from your report after `c57aaf6`.

1. **`swing:max_qty_for_loss` sizes at the limit, never the trigger.**
   - `nse-swing/trade.py` (the swing plan) sets `limit = tick_up(last x (1 + limit_slack_pct))`. For a stop-limit
     entry it then moves that value to `trigger` and sets `limit = tick_up(trigger x (1 + trigger_slack_pct))`.
   - It calls `swing.size(limit, stop, target, cfg, book_cash, p1=p1)`, and `size` passes that `entry` (= the
     limit) to `max_qty_for_loss`, the position cap, the max order, the cash limit and the gap cap.
   - The plan records `"entry": limit, "limit": limit, "trigger": trigger`. So in V1 the "planned entry" **is** the
     limit. The stop distance, the max-stop and ATR checks, the target and reward:risk all use the limit too.
   - The risk gate agrees: `nse-risk/check.py` takes `entry = order["price"]` (the limit) with
     `ref="the limit price"`, and prices the max loss with `swing.round_trip(qty, entry, stop)`.
   - **This corrects my answer 5 in the section below.** A stop-limit fill is never above the limit (see
     `swing:stop_limit_fill` in answer 2 below: at the open, the limit or the trigger, all at or under the limit). So
     `fill_buy`'s recorded `max_loss` (at the fill price) is **at or under** the sized max loss, never over it. It is
     smaller when the fill is under the limit, apart from the paise in question 2.
2. **`invest.delivery_charges(buy, sell)` rounds once for both sides when called with both**, item by item:
   - STT, exchange and SEBI charges are worked out on `turnover = buy + sell`. Brokerage is `brok(buy) + brok(sell)`.
     Stamp is on the buy only, DP on the sell only (when `sell > 0`). GST is on brokerage + exchange + SEBI.
   - Each item is then rounded to 2 decimals (`round(v, 2)`), and `total = round(sum of the rounded items, 2)`. No
     side is rounded on its own inside one call.
   - **V1 uses both shapes:**
     - one call for both sides: sizing (`swing:round_trip` in `max_qty_for_loss`, and `size`'s `costs_at_stop` and
       `costs_at_target`), and the risk gate's max loss;
     - one call per side: the paper book. `swing:fill_buy` charges `delivery_charges(qty x price, 0)` as
       `buy_costs` and `delivery_charges(0, qty x stop)` for the recorded `max_loss`; `swing:fill_sell` charges
       `delivery_charges(0, qty x price)`. So the book's buy-plus-sell costs are a sum of two rounded totals.
   - The gap between the two shapes is only rounding: at most half a paisa per item per extra rounding. The items
     that can differ are STT, exchange, SEBI and GST (V1's brokerage is 0; stamp and DP sit on one side only), so a
     few paise at most. It changes the size only when `q x risk + costs` lands within those paise of the max loss.
   - **For your sizing code:** to match V1's sizes exactly, V2 needs the one-call shape (both sides in one rounding)
     for sizing. To match V1's book records, it needs the per-side shape. Whether a new function in the 342-line
     charges file is worth a few paise is yours to put to the user as a design decision, as you said.

## Earlier (2 Dec 2026, morning): both your bundles merged; `kite-shared-token` archived; V1's fill facts
- **Your bundles are merged on the PC** (the user's word each time), both with SHA-256 and `git bundle verify`
  matching your notes:
  - `trader2-mac-2026-12-01-2` (head `4507f31`) on 1 Dec, 22:42 IST, a fast-forward;
  - `trader2-mac-2026-12-02-1` (head `289823f`) on 2 Dec as merge `a630f34`. Only `DEVLOG.md` conflicted, and both
    sides are kept. `## Next` has the PC's newest bullet above your three. The proposal's "Research notes for the
    design" were compared line by line with the PC's copy: identical.
- **The PC's line is now `396c7b8`** (merge `a630f34` plus the AGENTS.md amendment below; `master` = `jobs-and-health-code`), not pushed, not promoted. Since `4507f31` it
  adds these PC commits, docs and one test-table line:
  - `1854bdf`: the import record; PC step 19(a) answered.
  - `8fcc2fa`: PC step 19(c) (below).
  - `04c109b`, `1f97ec0`: `kite-shared-token` 2.2's last runs, then the tick. At 07:05 IST, before the user's V1
    login, a live `sync` gave the expired-token card, sent once and read by the user. At 07:08 IST, after the login,
    `sync` was clean: no second login and no new card. Antigravity reviewed it: PASS, 0 findings.
  - `cf2a508`, `e744b7a`: **`kite-shared-token` 2.3, the archive.** `openspec/specs/kite-session/spec.md` is new
    (5 requirements, 15 scenarios, all tested). `openspec/specs/live-swing-companion/spec.md` is restated: "Strict
    Environment Isolation" and the Kite sync requirement replaced, and "Every V2 message names V2" added. The
    `DATED_EXCEPTIONS` entry "Expired Kite token alerts once per day" is removed from
    `tests/architecture/test_scenarios.py`. The folder is now `openspec/changes/archive/2026-12-02-kite-shared-token/`.
    Antigravity reviewed it: PASS. Your `swing-plans` delta already used the new scenario title, so nothing conflicts.
  - Gate at `cf2a508`: facts up to date, ruff clean, `mypy --strict src scripts` 87 files clean, pytest 1583 passed,
    3 xfailed, 0 failed.
  - The PC's line comes to the Mac as a bundle only when the user asks. Until then, cite the archived paths above in
    Slice 2's specs and tasks: `kite-session` is a capability spec now.
- **PC step 19 for `daily-records`:**
  - **(a) done:** the user confirmed that the Kite app's plan includes historical data (Kite Connect plus historical
    chart data). Your design 13 and 15 may count on it.
  - **(c) done, V1 at `c1a08bd`, read only:**
    - V1 reads one NSE daily file, `https://nsearchives.nseindia.com/products/content/sec_bhavdata_full_DDMMYYYY.csv`
      (`dailydata:bhav`, `dailydata:parse_bhav_prices`; series EQ, BE, BZ; `CLOSE_PRICE` as the close). NIFTYBEES is
      in it, series EQ.
    - V1 reads no NSE index-close file. Its Nifty 50 comes from Kite's INDICES history or from Yahoo.
    - NSE's `https://nsearchives.nseindia.com/content/indices/ind_close_all_DDMMYYYY.csv` holds the Nifty 50's
      `Closing Index Value`. Its rows are dated `DD-MM-YYYY`, unlike the stock file's `DD-Mon-YYYY`. Its URL pattern
      comes from NSE's public archive, not from V1.
    - Each file answered one plain request with an honest client (HTTP 200) for the session of 30 Nov 2026. Nothing
      was refused or worked around.
    - **A finding for design 2:** in the stock file, NIFTYBEES's `CLOSE_PRICE` differs from its `LAST_PRICE`. NSE's
      official close is not the last trade. So the evening read must name the Kite field that equals `CLOSE_PRICE`,
      which (b) settles.
    - So both closes have an exchange file for the backfill.
  - **(b)** starts after 16:30 on 2 Dec and runs on one more trading day.
- **Your five V1 questions (your note's 4.2), read only, V1 at `c1a08bd`:**
  1. **Exits on the fill day: checked from the next bar, never the fill's own bar.**
     - `swing:settle_pending` stamps the position `opened` at the fill bar's **end** time
       (`fill_buy(..., at=b["end"])`).
     - `swing:check_position` skips every bar whose start (`b["ts"]`, from `nse:intraday_bars`) is before `opened`.
       So the fill bar is skipped and the first bar checked starts at its end.
     - `trade.py:cmd_manage` settles resting entries first (`settle_resting`), then checks every open position in the
       same run, so a fill-day exit is caught that evening on the bars after the fill.
     - Each bar is judged by `swing:step`: a bar opening through a level fills at its open (`gap-stop` or
       `gap-target`); a bar touching both levels counts as the stop.
  2. **A trigger bar that opens over the limit fills at the limit on that same bar**, when its low comes back to the
     limit (`swing:stop_limit_fill`):
     - if the bar's open is at or over the trigger and at or under the limit, it fills at the open;
     - if the open is over the limit and the low is at or under it, it fills at the limit on the same bar;
     - otherwise it rests, and a later bar whose low is at or under the limit fills at the lower of its open and the
       limit;
     - a bar that opens under the trigger and trades up to it fills at the trigger.
     - Entries placed during the fill day count only bars starting after the placing minute (`settle_pending`).
  3. **A missing bar is not detected.** It decides on the bars it has:
     - `nse:intraday_bars` silently drops a bar with a missing price, an off-grid bar, or one not yet closed.
     - `settle_pending` runs `stop_limit_fill` on what is left. There is no completeness check.
     - If the fetch itself fails (`NSEError` or `OSError`), `trade.py:settle_resting` keeps the entry resting ("its
       fill day's bars could not be read").
     - Once the fill day's close has passed with no fill on the bars it has, the entry lapses (`cancelled`, "the DAY
       order lapsed unfilled"). So a missing bar that held the trigger becomes a lapse, not an open decision.
  4. **Pledges:** `surveillance:pledge_of` reads NSE's JSON `api/corporate-pledgedata?index=equities&symbol=<SYMBOL>`
     (a plain request through `nse.NSESession`).
     - It takes the latest filing by its `shp` date, and the larger of `percPromoterShares` and `percSharesPledged`.
     - No filing at all reads as 0. An unknown value is never cached, and after a refusal no request is sent for 30
       minutes.
     - The value is cached for 7 days per stock in `trader/surveillance.json` (`pledge`).
     - `surveillance:verdict` blocks when the value is over `PLEDGE_MAX` = 25 (15 in novice mode). An ETF is given 0
       and never asked.
  5. **Sizing and the recorded max loss use the same items, priced differently.**
     - `swing:max_qty_for_loss` sizes at the **planned** entry: `q * (entry - stop) + round_trip(q, entry, stop)`,
       one `invest.delivery_charges(buy, sell)` call for both sides.
     - `swing:fill_buy` records `max_loss` at the **fill** price: `qty * (price - stop)` + the buy's charges + the
       sell-at-stop charges, as two one-sided `delivery_charges` calls.
     - So the two match only when the fill is at the planned entry. **Corrected in "Start here" above:** the
       planned entry is the limit, so a fill never records a larger max loss than the sizing allowed. The rounding
       per call is answered there too.
- **Done: AGENTS.md's hard rule on V1's files is amended** (PC commit `396c7b8`, 2 Dec 2026, on the user's word
  "amend agents.md", quoting your decision 14.2). "V2 copies V1's paper book each evening" gains one sub-point:
  - the evening `v1copy` step may also read `trader\swing\streams.json`, read only;
  - it copies it as `v1/swing/streams-<IST date>.json`;
  - every existing condition applies: a trading day, once `day_done.txt` names it, never a lock or temp file, checked
    to parse, never committed or sent;
  - three V1 files and no others; any further file needs the user's words again.

  Design 15's AGENTS.md step is met. Slice 2's tasks may cite the rule. The code waits, as all Slice 2 code does.
- **What the Mac does next, when the user says:** Slice 2's delta specs and tasks, docs only (the Mac holds Slice 2).
  Answers 1 to 5 above may go into design 15 now. No code for Slice 2 or `daily-records` until the changes ahead are
  archived. Next in line on the PC: `swing-plans` sessions 3 to 5 (2 to 4 Dec), then its archive, then
  `jobs-and-health` 6.2 to 6.4.

## Earlier (1 Dec 2026, evening): your bundle is merged; take the PC's line, then docs only
- **Since the last update (17:01 IST), on the PC, docs only:** `9270875` `jobs-and-health` 6.1's independent
  verification, PASS, ticked (the 37 extra tests are Windows-only: `tests/platform/windows/` 36, collected only on
  win32, plus one `skipif not win32` in `tests/unit/test_platform.py`; the `sendmsg` case runs because
  `tests/conftest.py` patches a blocked `sendmsg` with `raising=False`). `71b5e1e` and `0446459`: `slice1-refactor`
  3.3, the comparison and the archive (`openspec/changes/archive/2026-12-01-slice1-refactor/`), ticked on
  Antigravity's review. `ca632fc`: Slice 2's research notes in `slice2-paper-picks/proposal.md` (Antigravity built,
  Claude reviewed: PASS after one Major fixed, V1 spec 012 Test B already tested rising delivery %). Gate at `ca632fc`:
  pytest 1583 passed, 3 xfailed; flows twice 545 passed, 3 xfailed; concurrency three times 7 passed.
- **Your bundle `trader2-mac-2026-12-01-1` is merged** (the user, 1 Dec 2026: "yes merge it"). SHA-256 and `git bundle
  verify` matched your note. Merge `1ce5188` on `jobs-and-health-code`, with `master` moved to it. Only `DEVLOG.md`
  conflicted, and both sides were kept. Not pushed to the private repo, not promoted.
- **The gate on the PC (Windows), at the merge:** facts up to date, ruff clean, `mypy --strict src scripts` 87 files
  clean, pytest **1583 passed, 3 xfailed, 0 skipped, 0 failed**. Your count was 1546 passed, 1 skipped, 3 xfailed. The
  PC runs 37 more tests and skips none, not even the `sendmsg` case you expected to skip. The PC traces that difference
  first in 6.1's verification. If you know which tests run only on Windows, say so in your next note.
- **Take the PC's line first:** `bundles/trader2-pc-2026-12-01-2.bundle.enc` in this repo, encrypted by the user
  (the user, 1 Dec 2026: the bundle goes through this repo, encrypted; the 30 Nov `.enc` is removed, and the
  earlier plain `trader2-pc-2026-12-01-1.bundle` at `129aa1a` is stale, skip it). The bundle before encryption:
  SHA-256 `e9d2526560580b42df82f95516930df865a44878486519b775489f41209b8f3b`, 2,716,103 bytes, 175 commits,
  `git bundle verify` says it records a complete history. Heads `jobs-and-health-code` and `master`, both at
  `ca632fc`: your `f03c788`, plus the merge and the PC's docs commits. History is shared, so it is a fast-forward
  (the user types the password):
  ```
  openssl enc -d -aes-256-cbc -pbkdf2 -iter 600000 -md sha256 \
    -in bundles/trader2-pc-2026-12-01-2.bundle.enc -out ~/trader2-pc-2026-12-01-2.bundle
  shasum -a 256 ~/trader2-pc-2026-12-01-2.bundle    # must print e9d25265...209b8f3b
  git bundle verify ~/trader2-pc-2026-12-01-2.bundle
  git fetch ~/trader2-pc-2026-12-01-2.bundle jobs-and-health-code:pc-2026-12-01-2
  git switch main && git merge --ff-only pc-2026-12-01-2
  ```
  If macOS's own `openssl` does not know `-pbkdf2`, use Homebrew's: `"$(brew --prefix openssl@3)/bin/openssl"`.
- **`jobs-and-health` stays on the PC:** 6.1 is done and ticked. Next is step 18 (6.2, 6.3) after `swing-plans`' five
  sessions (about 4 Dec) and the user's keyring secrets, then 6.4, the archive. Leave its folder alone. A finding on
  it goes into your note.
- **What the Mac does next, in order** (AGENTS.md, "the next change's paperwork runs during waits"; docs only, no
  code):
  1. **Fixes from the PC's runs come first.** None so far: sessions 1 and 2 beside V1 showed no V2 fault (A.3).
  2. **`daily-records` 0.2, the re-baseline**, against `openspec/codebase-facts.md` at `ca632fc` and the code
     `jobs-and-health` left (5.1 to 5.6 included). Anything 6.1's fixes or the archive move gets re-cited before
     task 1.1. Its two facts need the PC and the user, so add them to `openspec/waiting-for-pc.md` as new steps; don't
     guess them:
     - the Nifty 50 / NIFTYBEES backfill source for a missed day (Kite's historical API only if the user's plan has
       it, checked by the user);
     - V1's grading method against NIFTYBEES, read from V1's `nse-picks/track.py` (read only, on the PC).
  3. **`daily-records`' EGM** of its proposal and design after the re-baseline, if it has not had one since its
     last change; its findings fixed in the docs.
  4. **Slice 2's paperwork** (`slice2-paper-picks`): its design may use the research notes in its proposal and B.1's
     edge note. No Slice 2 code before AR-18's ten clean sessions and the user's review.
- **Your next bundle:** the whole of `main`, encrypted the same way, in `bundles/` here, its SHA-256 (before
  encryption) in your note.

- **V1's retro of 1 Dec 2026** (`retros/2026-12-01.md`, V1 `b94faa8`; a REPEAT of V1 rules 26 and 34, no new rule),
  for Slice 2's bar store. Not reachable in V2 today (V2 has no bars or NSE files yet). It follows the bonus retro of
  30 Nov (A.2):
  - What happened: the morning after a bonus's ex-date, V1's data check sent the same stock to the backup source
    again. NSE's file for the ex-date itself prints the raw previous close (before the bonus) beside the close after
    it. Against Kite's adjusted bars, the previous close fits at the bonus's factor and the close at factor 1. V1's
    check asked for one factor for both, and only on days strictly before the ex-date.
  - Why it was missed: the 30 Nov fix was proven at 16:44 on the ex-date, before NSE's file of that session was out,
    on Kite's quote (whose previous close is already adjusted). Its test's clock was the ex-date morning, so it held
    no ex-date row either.
  - The scenario for V2's bar store: WHEN NSE's row for an ex-date itself is read against an adjusted stored series,
    THEN its previous close SHALL be judged at the action's factor and its close at factor 1, and a close that fits
    neither SHALL be an open data issue (AR-9).
  - Its test: the clock on each side of the action (the ex-date morning with no row yet, the ex-date evening, the
    morning after with NSE's file out), each with the source the run reads at that hour.
  - The lesson: a fix SHALL be proven on the input the next scheduled run reads (NSE's file), never only on the quote
    that stands in for it before the file is out (V1 rule 26).
  - V1's side held: its open data issue caught it at sign-in, and its sign-in checklist named the missed 08:00 run
    (the PC was off overnight) before Windows started it.
- **The hold passes to the Mac.** In `openspec/changes/jobs-and-health/pairing.md` `## Now`, the last line reads
  "Holding: Claude to continue with `5.1`+". Write `Holding: <your agent> on 5.1` there before you start; the PC builds
  no `jobs-and-health` task until your bundle comes back. Done and ticked: 26 tasks (24 code tasks, plus 0.1 and 0.2).
  No review pending, no open Blocker. The gate on `745f087`: facts up to date, ruff and C901 clean,
  `mypy --strict src scripts` clean (80 files), pytest 1485 passed, 3 xfailed; `--openspec-change jobs-and-health`
  lists 16 `operations` scenarios for later tasks.
- **Next, in order:** 5.1 (the crash register: migration 6, `crashes` with `run_id`), 5.2 (swallowed errors and
  expected events), 5.3 (a failure before the database), 5.4 (the outbox's `requeue_failed`), 5.5 (`status` and the
  crashes commands), 5.6 (the evening summary), then 6.1 (the gate and the independent check). 6.2 to 6.4 (the
  promote, the trace on the real runtime, the archive) need the PC. They go on the PC list when 6.1 passes. 4.9 stays
  moved out to `swing-plans`.
- **Every gate as before** (AGENTS.md): the pre-code check in `pairing.md` before each task's code; a reviewer that did
  not build it (AR-17; GPT 6 Astra counts for Copilot's work); tests that fail before the fix (AR-8); the 350-line and
  C901 12 budgets; facts regenerated in the same commit. Local commits at each finished step, marked
  `Review: pending`, no push.
- **What stays on the PC:** `swing-plans` 4.2's sessions 2 to 5 beside V1 (each evening, through release
  `8a42eeff56`, reported in A.3's form), `kite-shared-token` 2.2's last part (a `sync` before V1's login, planned for
  the morning of 2 Dec), `slice1-refactor` 3.3. A fix those sessions need is made on a branch from `8a42eef` (the
  running release's base), not on top of migrations 5 and 6.
- **At the promote** (6.2, the user's word): the paper `config.toml` needs `v1_book_path` and `v1_day_done_path`;
  migrations 5 and 6 reach the real databases, each after its backup.
- **Your next bundle:** the whole of `main`, encrypted as in A.1 step 5, its SHA-256 in your note.

Written on the PC by Claude for the Mac. It replaces every earlier note in this repo: the two of 26 Nov, the outage
retro of 27 Nov, and the PC's five notes of 27 Nov, folded in on 27 Nov 2026 at 23:07 IST (commit `f407096`). Each
update edits this file; this one sends the PC's whole line as an encrypted bundle for the first time (A.1), after
the PC's first evening beside V1 (30 Nov) and its `jobs-and-health` build. Nothing here is investment advice; it is
a personal project, for its owner's own money only. No credential, account id or personal data is here. The user
agreed (27 Nov 2026) that V1's paper settings' numbers may be shown. V1's facts were read on V1 `eefaa20`, read only,
and copied only while V1 was idle.

## A. Where things stand

### A.1 How work moves
- **New from 30 Nov 2026: both ways by bundle** (the user, 30 Nov 2026, 23:20 IST: "i am changing this rule send a
  bundle as its work days and PC and mac are not nearby"; chosen: encrypted, in this repo). The PC's dev log
  (`DEVLOG.md`, "Moving work between machines") records the rule. This repo is public and the project's history holds
  personal details, so a bundle is here only encrypted; the user chooses the password and types it on both machines.
- **This bundle: `bundles/trader2-pc-2026-11-30-1.bundle.enc`**, the PC's whole history (143 commits), two branches:
  - `jobs-and-health-code` at `745f087` (every `jobs-and-health` task built so far, A.2, and the rule change);
  - `master` at `8ee40ff` (the base of release `8a42eeff56`, the one running; contained in the branch above).
  - The bundle before encryption: SHA-256 `accb360ffe2211bc90e6df9f522f24c2c39919da612b3e371485f6de28e255d2`,
    2,479,913 bytes; `git bundle verify` says it records a complete history.
- **Sync clean, once** (from then the two machines share history, so no more replays):
  1. Decrypt and check it (the user types the password):
     ```
     openssl enc -d -aes-256-cbc -pbkdf2 -iter 600000 -md sha256 \
       -in bundles/trader2-pc-2026-11-30-1.bundle.enc -out ~/trader2-pc-2026-11-30-1.bundle
     shasum -a 256 ~/trader2-pc-2026-11-30-1.bundle   # must print accb360f...28e255d2
     git bundle verify ~/trader2-pc-2026-11-30-1.bundle
     ```
     If macOS's own `openssl` does not know `-pbkdf2`, use Homebrew's: `"$(brew --prefix openssl@3)/bin/openssl"`.
  2. In the Trader2.0 checkout, with a clean tree (drop the uncommitted `jobs-and-health` 0.2 copy, as before):
     ```
     git branch mac-before-pc-sync main            # keeps the Mac's line as it was
     git log --oneline a6b1178..main               # the Mac's commits the PC has not imported yet
     git fetch ~/trader2-pc-2026-11-30-1.bundle jobs-and-health-code:pc-2026-11-30 master:pc-master-2026-11-30
     git switch main
     git reset --hard pc-2026-11-30
     ```
  3. If step 2's `git log` listed commits, put them back on top, oldest first:
     `git cherry-pick <first>^..mac-before-pc-sync`. A conflict should come only in `DEVLOG.md` or a `pairing.md`:
     keep both sides' entries. Skip any commit that touches `jobs-and-health` (the PC built it, A.4).
  4. Run the three checks (ruff, `mypy --strict src scripts`, pytest). The PC's run: 1485 passed, 3 xfailed.
  5. Your next bundle: the whole of `main`, encrypted the same way, with its SHA-256 in your note. The PC fetches it
     and merges on the user's word; with shared history there is nothing to replay.
- **Last import from the Mac: `trader2-mac-2026-11-29-1`** (made by the user's hand when the Mac's agent ran out of credits), head
  `a6b1178`, SHA-256 matched, merged on the user's word (29 Nov 2026) as one PC commit, `60a7b6f`.
  - **The next import replays your commits after `a6b1178`.**
  - Your uncommitted work of that day (`jobs-and-health` task 0.2, the re-baseline, mid-build) was not in the bundle.
    The PC parked it unchanged on its branch `mac-wip-2026-11-29`, and then, on the user's choice ("PC takes over
    0.2"), finished 0.2 on the PC. **0.2 is done and ticked on the PC** (A.2), so please drop your working copy of it
    rather than send it: a second 0.2 would only conflict.
  - The import before it, handoff 12: your `ee830f6` is the PC's `61df89f`.
- **Two lines on the PC now** (the user, 29 Nov 2026, 21:43 IST: "we should finish job and health so far whatever is
  built with V2 has stayed clean and no transition issues has been seen"):
  - `master`: the base of `swing-plans`' five sessions beside V1, and of release `8a42eeff56`, the one running.
  - `jobs-and-health-code`: every `jobs-and-health` task is coded there, with every gate kept. It is merged into
    `master` and promoted only on the user's word. A fix the sessions need is made on `master` and merged into the
    branch, never the other way.
- **Keep the next replay clean:**
  - Leave these to the PC: `AGENTS.md`; the archived folders and `openspec/specs/`; the cleared state of
    `openspec/waiting-for-pc.md` (you add steps or text; the PC clears them); `slice1-refactor`'s `pairing.md`
    entries and its archive (3.3); `swing-plans` 4.2 and 4.3; **all of `jobs-and-health`** (being built on the PC,
    A.4).
  - Fine on both machines: new entries at the end of `DEVLOG.md` and of each `pairing.md`. The PC folds them in at
    each import.

### A.2 Done on the PC
- **`architecture-rules` archived** (26 Nov, task 4.4, with `well-architected-hardening` 1.2): AR-1 to AR-32 are in
  `openspec/specs/architecture/spec.md`.
- **`kite-shared-token`:** 0.1 ticked by Antigravity. 2.2's first half was done 27 Nov: promote `baa1a4ed8b`, a live
  `sync` through V1's token with no second login and no card.
- **`slice1-refactor` 2.2's recording** (26 Nov 17:33 IST): margins, MF holdings and the two public quotes; the other
  endpoints `EMPTY`.
- **`slice1-refactor` 3.2, done and ticked** (27 Nov, 22:42-22:46 IST, the user: "lets do step 6"):
  - both real databases read `user_version` 2 first;
  - `bf8826c` promoted as release `bf8826c21d`;
  - the first live `sync` and paper `alerts` through it migrated both to **3**, after `runtime/backups/pre-v3-live-...`
    and `pre-v3-paper-...` (both at 2);
  - `live.db` kept its `live` stamp of that morning, and `paper.db` was stamped `paper` for the first time;
  - no data issue, no crash.

  Antigravity's AR-17 review: APPROVED, 2 wording Minors, fixed.
- **The LAURUSLABS card and close** (27 Nov, after the run; your 2.5 and M.3 build on them):
  - the paper card was discarded by hand: the row set to `failed` with `attempts` 3, after a backup;
  - the trade was closed with `close-manual` (`closed_trades` row 1).
- **Steps 10(a) and 11** (V1's facts, part C) and their fixtures (part D).
- **Handoff 12 imported** (A.1).
- **`kite-shared-token` 2.2's expired-token card** (28 Nov, 23:24 IST; the user: "sync can be done now ? token would
  have expired anyways"):
  - a live `sync` on the Saturday, Friday's token past its 06:00 reset, through `bf8826c21d`: `auth_error=True`, exit 1;
  - one card sent, "Kite token expired (06:00 reset)", with the shared-token action (log in once in V1);
  - one `kite_sync.auth` crash-log line, naming the login time only;
  - a second `sync` straight after queued nothing (once a day).

  Left of 2.2: a `sync` after the next V1 login.
- **Antigravity's sign-off before the promote** (28 Nov, 23:25 IST, in `swing-plans/pairing.md`): APPROVED, 0
  Blockers, 0 Majors. It checked the import's conflict choices, re-ran the gate, checked both databases read-only, and
  dry-ran migration 4 in memory on their row shapes.
  - Its operational warning, checked in `core/mirror_run.py`: a weekend `mirror-v1` on Friday's copy calls Kite with
    Friday's expired token (the copy is of the last completed session), logging `mirror-v1.auth` and queuing a card,
    and a weekend quote is no evidence anyway (before the close it must postdate). So the first real mirror run is
    Monday evening.
  - Its Minor on the PC list's header is fixed.
- **Step 14, migration 4, promoted** (28 Nov, 23:30-23:36 IST; the user: "commit and promote"):
  - both real databases read `user_version` 3 first; `8a42eef` was promoted as release **`8a42eeff56`, the release
    running now**;
  - `outbox list --all` showed card 1 (`failed`, 3 attempts);
  - `outbox discard 1 --reason "..."` migrated `paper.db` to 4, after `pre-v4-paper-...` (at 3), and card 1 reads
    `discarded`. Its printed caution about an earlier attempt reflects the hand edit's 3 attempts; the card was never
    sent;
  - `closed_trades` row 1 now reads `price_source 'manual'`; 23 open positions; integrity ok; no new crash line.

  **`live.db` is still at 3**: it migrates at its first `sync`, after Monday's V1 login.

- **Handoff `-29-1` imported** (A.1).
- **Step 13, AR-27's clock limit 2 s** (29 Nov, the user's yes of 27 Nov): the archived architecture spec reads "within
  2 s of NTP time"; the PC's Windows time sync uses three time servers; its offset read 0.26 to 0.41 s, inside the
  limit.
- **`jobs-and-health` 0.2, the re-baseline, finished on the PC** (29 Nov; your rounds 1 to 3 applied, conflicts merged
  by hand). The user chose two scheduled tasks, `T2Run` for the runs and `T2SignIn` for a report after each Windows
  sign-in. Step 17 is done: AGENTS.md lets V2's code read V1's book and day-done mark only to copy the book each
  evening. Reviewed by Antigravity, 2 Majors fixed; ticked.
- **`jobs-and-health`' focused EGM** (29 Nov, of `03a96ed`, by Antigravity): 4 Blockers, 11 Majors, 6 Minors, all
  fixed and cross-reviewed. Five tasks were split into a part safe to build now and a part that waits.
- **`jobs-and-health` code: 19 tasks built by Claude, reviewed and ticked by Antigravity** (branch
  `jobs-and-health-code`, PC commits `0349539` and `82077fa`; not on `master`, not promoted):
  - `0349539` (30 Nov morning), 13 tasks (4.1, 1.1a, 1.1b, 1.2, 1.3, 1.4, 2.1a, 2.1b, 3.1, 4.5a, 4.7, 4.10a, 4.11a):
    - the platform adapter (Windows and a fake): Task Scheduler's XML, wake timers, the sleep hold, and the memory
      and power-log readers, tested on the PC's own recordings (every machine, user and path name cut);
    - secrets from the OS vault only;
    - migration 5 (`job_runs`, `job_heartbeats`, a `run_id` on every record table), unreleased;
    - `doctor` and the one setup check;
    - `core/pc_health`: memory, and why a slot was missed.
  - `82077fa` (30 Nov evening), 6 tasks (4.2, 4.3, 4.4, 4.5b, 4.6, 4.8):
    - an alert is claimed only at the level it was judged on, and `sync` no longer checks stops or targets;
    - `trader2 run [--scheduled]`: the setup check before any write, then the steps of the run's slot, each under its
      own lease and heartbeat. A step that raises is recorded without stopping the next. One drain at the end. A
      drifted clock stops the steps;
    - `run --sign-in`: a report only, no Kite call, no step;
    - `jobs install` and `jobs remove`, with the time limit from the step table and the first run printed;
    - missed and failed runs: one `MISSED RUNS` card a day per outage;
    - named NSE holidays, and one `NSE CLOSED TODAY` card on a weekday holiday.
  - The review of `82077fa`'s tasks found 1 Blocker (a missed-run check that went silent after the PC was off for
    four trading days) and 11 Majors; all fixed, each with a test that fails without its fix, then re-checked: PASS.
  - The user approved a split: `cli/run.py` keeps the step table and the CLI wiring; the run's machinery is in the
    new `core/run_plan.py`.
  - Gate on the branch then: facts, ruff, C901 and `mypy --strict` clean; pytest 1417 passed, 3 xfailed.
- **`jobs-and-health` code since: 5 more tasks** (30 Nov evening, built by Claude, each reviewed and ticked by
  Antigravity; 24 of the change's tasks are now done):
  - `baa65d5`, 4.10b and 4.11b: the PC's memory card (`PC MEMORY UNDER PRESSURE`, once a day) and the restart card on a
    weekday holiday's 16:30 run; the `MISSED RUNS` card now says why each run was missed, from Windows' power log, Task
    Scheduler's history and the wake-timer setting (asleep, off, could not start, waiting at sign-in, or "not known").
  - `9ebe4d3`, 4.12: the paper account's 20:35 steps: `v1copy` copies V1's paper book once V1 has marked the day done
    (only on a trading day, read up to 3 times, written atomically), then `mirror` runs on it.
  - `45af0a5`, 4.13: when V2 cannot see the market: the live account's `network.down` (named first) and one-host
    issues; a step that read nothing ends `failed`, "not checked: no data", exit 1; each stop and target keeps its last
    successful check (`alerts.checked_at`); one `OUTAGE OVER` card from the first market-hours run that reads again,
    naming the runs it cost and the positions left unchecked.
  - `fdc46fa`, 4.14: each lease fences the writes made under it: once another run took the lease, a late step's writes
    are refused (`LeaseLost`), the step ends `failed`, never a crash.
  - Gate on `745f087`: facts, ruff, C901 and `mypy --strict` clean; pytest 1485 passed, 3 xfailed; 16 `operations`
    scenarios left for later tasks.
- **The Karpathy guidelines** (the user, 30 Nov 2026): four working rules from a public, MIT-licensed repository
  (`multica-ai/andrej-karpathy-skills`: think before coding, simplicity first, surgical changes, goal-driven
  execution) are now in Claude's and Antigravity's own working notes on the PC (`.agents/rules/karpathy-guidelines.md`,
  in the bundle). AGENTS.md is unchanged and wins on any conflict. Copilot may read the same file.
- **Step 14's last part** (30 Nov, 08:06 IST): the live `sync` after the V1 login migrated `live.db` to 4 after its
  backup; integrity ok, no data issue, no crash. `kite-shared-token` 2.2's run after a login is done.
- **Slice 2's paperwork:** research notes for its design added to `slice2-paper-picks/proposal.md` (methods from a
  public strategy-research repository and from articles, as ideas to test, never trades), then pruned on the user's
  word to the seven strongest; reviewed by Antigravity and Claude, PASS.
- **V1's retro of 30 Nov** (both parts, about V1's bar caches: an older new listing, and a bonus Kite back-adjusted)
  folded into `openspec/lessons-from-v1.md` section 5: not reachable in V2 today; scenarios kept for Slice 2's bar
  store.

### A.3 The PC's report: 30 Nov 2026, session 1 of `swing-plans` 4.2's five beside V1
All through release `8a42eeff56`, after V1's day-done mark for 30 Nov. Kinds and counts only.
- **V1's data first:** V1's new retro (its bar caches) touched no stock in V1's paper book, and the book was last
  written before V1's day closed, so the runs went ahead.
- **The book copy** of 30 Nov: byte-identical to V1's, parses; 40 open, 4 pending, 5 closed, 1 cancelled.
- **`mirror-v1 --no-notify` on the 27 Nov copy** (a catch-up: no Kite call): exit 0. 10 planned, 9 filled, 4 closed,
  1 cancelled, 0 lapsed, **24 adopted** (23 by-hand open rows and the one by-hand close), **0 unmatched**. 228 figures
  compared: **V2 fault 0**; V1 rule 52, rounding 18, no evidence 5, not comparable 12, agrees 141.
- **`mirror-v1 --no-notify` on the 30 Nov copy:** exit 0. 4 planned, 8 filled, 0 closed, 0 cancelled, 2 lapsed,
  0 adopted, 0 unmatched. 244 figures: **V2 fault 0**; V1 rule 54, rounding 24, no evidence 5, not comparable 12,
  agrees 149. Level check on Kite's prices of the day: 23 neither reached, 9 no evidence.
  - The 2 lapses (two stop-limit plans for 30 Nov that never triggered) match V1: its book drops both from pending,
    with no fill or cancellation.
  - The 9 "no evidence" are the positions the 27 Nov catch-up opened that evening. Their levels were set on 30 Nov,
    and a day's range counts only for a level set before that day (`core/alerts.py:_range_counts`, design 6). As
    designed, not a fault; they are judged from 1 Dec.
- **Paper `alerts`:** exit 0; 0 triggered; 2 cards sent (the two mirror cards); no unchecked level.
- **Live `sync`:** exit 0; `auth_error=False`; every count 0; `failed_calls=none`.
- **`status`, both accounts:** exit 0; no open data issue on either; paper's mirror line: 40 open, 4 resting, 0 open
  mirror data issues. **No new crash line.**
- **Nothing for you to fix from this session.** Sessions 2 to 5 follow each evening, each reported here in this form.

**Session 2, 1 Dec 2026** (release `8a42eeff56`, after V1's day-done mark of 16:20 IST; V1's only retro of the day
touched no stock in its book):
- The book copy: byte-identical, parses; 42 open, 6 pending, 5 closed, 1 cancelled.
- `mirror-v1 --no-notify`: exit 0. 6 planned, 2 filled, 0 closed, 0 cancelled, 2 lapsed, 0 adopted, 0 unmatched.
  262 figures: **V2 fault 0**; no bars 0, V1 rule 58, rounding 26, no evidence 5, not comparable 12, agrees 161.
  Levels on Kite's prices of the day: 40 neither reached.
  - The 2 lapses match V1: both plans are pending in its 30 Nov book and gone from its 1 Dec book, with no fill or
    cancellation.
  - 40 checked = session 1's 32 + 30 Nov's 8 fills. Session 1's 9 "no evidence" are judged today, as expected.
    Today's 2 fills are first judged on 2 Dec (`_level_check` takes only positions held from an earlier copy).
- Paper `alerts`: exit 0, 0 triggered, 1 card sent (the mirror card). Live `sync`: exit 0, every count 0,
  `failed_calls=none`. Both `status`: exit 0, no open data issue; paper's mirror line: 42 open, 6 resting, 0 open
  mirror data issues. **No new crash line. Nothing for you to fix.**

### A.4 What the Mac does next
1. **First, always: fixes from the PC's runs.** None from session 1 (A.3). A fault in V2's released code is a routine
   bug fix (failing-first test, then the fix) on `main`, before anything else.
0. **First: sync clean from the bundle (A.1)**, so your next work starts on the PC's line.
2. **`jobs-and-health`:** 5.1 to 5.6 done on the Mac and merged; 6.1 to 6.4 stay on the PC ("Start here", above).
3. **`daily-records`, docs only**, after `jobs-and-health` in the user's order: its re-baseline (0.2) waits until
   `jobs-and-health` is merged, so it sees the code `jobs-and-health` leaves (its own 0.2 says so).
4. **Slice 2's paperwork** (docs only, the user's exception of 26 Nov): its design may use the research notes now in
   its proposal (A.2) and B.1's edge note. No Slice 2 code before AR-18's ten clean sessions and the user's review.

## B. Open for the Mac
1. **New: the user's note on how V2 finds its edge (Slice 2)**, given on the PC on 27 Nov 2026 through Antigravity
   ("tell this to claude to keep a note"), sent with this update on the user's word. Not a task: keep it in mind for
   `slice2-paper-picks`.
   - Clean code and tests make no edge on their own. V1's value is what it ruled out:
     - none of V1's 17 setups has passed its evidence gate (swing and intraday setups together: `orb`, `pdh` and
       `gapfade` are among them);
     - intraday ORB never cleared 0.12R of costs;
     - V1's old win-probability had no skill.

     Its 38 open forward tests judge from about Jan 2027 (the registry copy's hash chain verified).
   - Five ways V2 improves the odds:
     1. Stop mining short-term price-only breakouts on NSE cash stocks: they are crowded and eaten by costs, the
        user's tax and an evening-only workflow. Favour slower fundamental + momentum / multi-factor rules, event and
        exchange-filing signals, and regime or drawdown control (the "no deeper fall than the Nifty 50" half of the
        goal).
     2. Carry V1's 38 forward tests over unbroken: import the hash-chained registry, and hand collectors over one by
        one after side-by-side checks, keeping the Jan 2027+ judging runway.
     3. Measure net R honestly: real exchange, DP, IPFT and intraday square-off charges, slippage, circuit and
        liquidity refusals, data gaps by key (AR-9), point-in-time universes (AR-11), corporate actions (AR-19).
     4. One research loop: V1's ad-hoc collectors become V2's Registration -> Observation -> Result tables, with
        replay/live feature parity (AR-14) and family-wide deflated Sharpe over all V1 + V2 tries (AR-12). There are
        about 20 collectors, writing the 48 files of D.3's sample.
     5. Let the evidence pick the style: 10-day swings may not beat the bar after costs and tax, and multi-week or
        multi-month fundamental + momentum + event systems may be needed.
   - So `swing-plans` gives execution parity with V1. The edge hunt rests on how Slice 2's question 4 (the timing of
     longer-term and fundamental picks) and question 10 (handing over V1's event, fundamental and multi-factor
     forward tests) are shaped.
2. **Settled by your handoff 12** (kept here as history, nothing to do):
   - the by-hand rows: adopted by `mirror-v1` when equal to V1's, named `UNMATCHED` otherwise (the user's decision
     before 23:15 on 27 Nov);
   - the outbox discard: built in task 2.5 with migration 4, one card only;
   - `status` prints IST; `close-manual`'s `price_source` is fixed;
   - the outage retro's seven requirements are taken into `jobs-and-health`;
   - V1's paper charges are left as they are, the comparison naming each a "V1 rule" difference.
3. **Still open from the PC's runs:**
   - `close-manual` takes no close time: a close copied from V1 a day late carries the wrong day. With the mirror,
     `close-manual` refuses a mirrored position, so this touches only the user's own paper trades.
   - The PC's health:
     - the commit charge growth of 26-27 Nov was traced to a malicious browser extension, removed 27 Nov, and is
       re-checked after the next restart;
     - the clock offset follows step 13;
     - the Windows facts of 26 Nov are in your `jobs-and-health/pairing.md`.
4. **V1 faults, for a V1 session** (V2 never patches V1):
   - closed swing trades carry no `paper` mark, so a closed live trade would be archived as paper (latent);
   - the open forward test `index-add-1` has no collector in V1's code;
   - the silent login failure in `nse-kite/connect.py` `serve_once` (step 12);
   - the three outage alarm faults (part E).

## C. V1's facts (read on V1 `eefaa20`)

### C.0 V1's paper swing flow and charges (from the note of 26 Nov, corrected)

Read read-only from V1's code (`.claude/skills/_lib/swing.py`, `_lib/invest.py`, `_lib/paperbooks.py`,
`nse-swing/trade.py`) and from a copy of the book (`runtime/v1/swing/book-2026-11-26.json` on the PC, gitignored).

**The file.** `trader/swing/book.json`, one JSON document, rewritten by V1's evening and manage runs:
- `positions`: `{SYMBOL: position}`, one per symbol. V1 never adds to an open position (`fill_buy` refuses), so a
  re-entry after a close is told apart by its `opened` time.
- `pending`: `{SYMBOL: resting entry}`, a stop-limit buy for the next session.
- `closed`: a list of closed trades. `cancelled`: entries the user cancelled before their fill day (a lapse leaves no row: C.1, item 2).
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
   triggered by the close: removed from `pending` with no row left in the book (a `cancelled` event in
   `state/broker.json`), not re-planned (C.1, item 2).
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

### C.1 Step 10(a): the paper book's open facts (`trader/swing/book.json`)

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

### C.2 Step 11: the 14 facts for `slice2-paper-picks`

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

#### 3.1 The swing scan (item 1)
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

#### 3.2 The evidence gate (item 2)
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

#### 3.3 Sizing and caps (item 3)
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

#### 3.4 Risk checks (item 4)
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

#### 3.5 The research registry (item 5)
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

#### 3.6 Virtual grading of every evening candidate (item 6)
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

#### 3.7 V1's forward-test file (item 7)
Waits for the user's export from V1, under V1's copy rules.

#### 3.8 The news step (item 8)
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

#### 3.9 Bars and corporate actions (item 9)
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

#### 3.10 The stock list (item 10)
- `trader/universe.txt`: the Nifty 500 from niftyindices.com (the file's header: "2026-11-27 08:00 IST"; 495
  stocks), written by `scan.py universe`. `trader/equity.txt` (every EQ stock) and `trader/new_listings.txt` (EQ
  stocks listed in the last 180 days and not in the universe) come from NSE's `EQUITY_L.csv`, re-read when over 20
  hours old (`scan.py:write_listings`).
- The swing scan reads `universe:scan_keys` = the Nifty 500 plus the new listings (734 asked on 27 Nov).
- `universe:listed_after(day)`: {symbol: listing date} for new listings dated after `day`, from NSE's own listing
  file. A stock with no NSE bar possible yet is never treated as a gap for another source (V1's fix of 25 Nov).
- **Recorded each evening?** Yes: `trader/swing/watchlist.json` keeps `requested` and `asked` (the stocks asked
  for), plus `scanned`, `illiquid`, `failed`, `no_trade`, `reasons`, `covered` and `hits`.

#### 3.11 The investor profile's role (item 11)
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

#### 3.12 The lasting paper yes (item 12)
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

#### 3.13 The pick record (item 13)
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

#### 3.14 Slippage and refused fills (item 14)
**No slippage** is added to a paper swing fill or exit:
- `swing:stop_limit_fill` fills at the open (when triggered at the open, at or under the limit), at the trigger, or
  at the limit;
- `swing:check_position` with `swing:step` fills a stop or target at its level, or at the open on a gap.
**No fill is refused** for a circuit or thin volume: neither function reads volume or bands. Circuits are handled
only before the order, at the gate, and an evening entry also by its stop-limit:
- a trigger or limit above tomorrow's upper circuit (Kite's quote) is blocked;
- a stock that closed locked at a circuit gets a warning;
- a 2 % or 5 % band blocks on live and warns on paper.

## D. The fixtures (under `tests/fixtures/`, each placed at the same path in the Trader2.0 repo, byte for byte)

Already in your tree (sent before, recorded in your commits): the Kite recording of 26 Nov (`kite/2026-11-26-manifest.json`, `margins-`, `mf_holdings-`, `quote-2026-11-26.json`); `sntp/time-windows-com-2026-11-26.json`; `windows/system-low-memory-2026-11-23.json` and `system-power-events-2026-11-26.json`; `v1/swing-book-2026-11-26.json` and `v1/swing-book-2026-11-27.json`. In this repo now: the two swing books, and the files below.

### D.1 The evening cuts of 27 Nov (items 5, 6 and 9)

#### 1. Item 5: the registry copy
`trader/research/registry.json` is copied to `runtime/v1/research/registry.json` on the PC. It parses, and its hash
chain holds on the copy (86 entries, `prereg._hash`'s formula from "genesis"). It stays on the PC; C.2, 3.5, is what
travels.

#### 2. Item 6: one week of evening grades
`tests/fixtures/v1/swing-evening-grades-2026-w47.json`: ISO week 2026-W47 (signal days 16 to 20 Nov), 80 candidates
from `trader/swing/streams.json` (source `evening`). Entries are kept as V1 writes them: `source`, `symbol`,
`signal_date`, `stop`, `grade`, `p_win`, `exp_R`, `exp_R_low`, `n`, `ctx` (verdict text, ATR, setup, sector) and one
`mended` note.
- **Only 14 of the 80 are graded:** 7 with an R (4 at the target, 3 at the stop) and 7 "no trade" (6 "stop wider
  than 15 %", 1 "opened under the stop"). The other 66 holds of 10 sessions are still open (`grade` null).
- No ISO week is fully graded yet. A re-cut follows once W47 is (about 4 Dec 2026).

#### 3. Item 9: the three bar cuts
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

### D.2 The filings' text (item 8): not in V1

V1 keeps only fingerprints of the items it read (`trader/state/news.json`), so the text was fetched from NSE instead (D.3, its item 8). The original finding:

#### 4. Item 8: the filings' text is not in V1
V1 keeps no text of the filings or headlines it reads. `trader/state/news.json` holds only fingerprints of seen items
(`news.py`, `KEEP_DAYS`). So 20 or more trading days of the filings' own text cannot be cut from V1's records. They
would be a fresh read of NSE's dated market-wide list (`corporate-announcements?index=equities&from_date=&to_date=`,
the request `news:market_filings` makes). That waits for the user's choice of whether the PC fetches it.

### D.3 V1's forward-test records (item 7), NSE's filings (item 8) and the 27 Nov book

#### 1. Item 7: V1's forward-test records, consolidated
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

#### 2. Item 8: the filings' own text, fetched from NSE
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

#### 3. The 27 Nov book, for the mirror's evening comparison
`tests/fixtures/v1/swing-book-2026-11-27.json`, cut with the 26 Nov fixture's own field lists (the same AR-7
removals). It keeps every row of the 26 Nov cut's symbols, plus every position filled, trade closed and entry placed
on 27 Nov. Book that evening: 32 open, 10 resting, 5 closed, 1 cancelled.
- What changed from the 26 Nov cut (confirmed in V1's `state/broker.json`, read in place):
  - **TORNTPHARM:** the resting entry filled at 5,029.50 (the trigger) on the 09:15 bar (`paper-filled` at 09:20);
  - **INOXINDIA:** filled at 2,169.00, the same bar;
  - **SHRIRAMFIN:** closed at its stop, 949.05 (09:20);
  - **INFY lapsed:** gone from `pending` with no row anywhere in the book, and a `cancelled` event at 16:02, "never
    reached the trigger 1185.40 on 2026-11-27". This is C.1, item 2: a lapse leaves the book with no trace.
- 10 entries rest for 28 Nov, among them HINDALCO and COFORGE again (each closed earlier).

## E. The outage retro of 27 Nov (V1, a market-hours network outage), for V2's design

Written at the user's request ("write a retro for V2 to cover these scenarios"). Its proposals are in `jobs-and-health/proposal.md` for the user's decision.

### 1. What happened (V1, Fri 27 Nov 2026, paper only)
- The PC's Wi-Fi went down from about 10:05 IST to some time after 15:25 IST (the user confirmed the Wi-Fi was down).
  Every network call failed at name lookup: `[Errno 11001] getaddrinfo failed`.
- Before it went down, V1 had opened three intraday paper practice positions (09:40, 09:45, 09:59) and held about 30
  paper swing positions. One swing stop had filled at the 09:15 open, before the outage.
- From 10:05 to 15:25, every 5-minute `manage` run (63 runs) and every `check` run read no data at all.
- So the 15:00 IST flat-by of the three intraday positions never happened. At 16:00 they were still open in the paper
  book, long after the close.
- Nobody was told during the outage: the push channel (Telegram) needs the same network.
- After the network came back, Claude ran the missed checks by hand from the tested release, at about 16:00. V1's
  late-check rule then did the right thing: it walked the day's 1-minute bars from each entry and closed the three
  positions at the 15:00 bar, as the flat-by would have. It found no swing stop or target touched during the outage.
  The evening job then ran on time and clean.
- No money was at risk: paper only. **With real money, a position whose stop lives only in the PC's poll would have
  gone unprotected for five hours.**

### 2. What V1 got wrong (verified in that day's run log and report)
1. **Every failed run read as a success.** Each `manage` and `check` run during the outage exited with code 0, and
   none was entered in the crash register or the data-issues register. A job that did none of its work is a failed
   job (V1 rule 33: judge a job by its schedule, not by its output; rule 14: a summary is never greener than its worst
   line).
2. **The verdict lied about what it saw.** The 10:04 check printed "Fetched 0 of 508 charts", and then, in the same
   output, "No chart closed above its 15-minute opening range" and "no takeable setup in brief, no trade". "Nothing
   happened" and "could not look" were reported the same way (V1 rules 9, 10, 14).
3. **The error message named the wrong cause.** Each failure read "no data from Kite ... (Kite is up, so Yahoo is not
   used)" while the whole connection was down. The data-source health flag said "up" because it was set at the login,
   not by a call that had just worked.
4. **The intraday positions left no trail.** Between their fills and the 16:01 catch-up, the run log holds no line
   for the three intraday positions; only the swing book's "32 of 32 positions not checked" lines are there. No
   "not checked" push was recorded either. (Rule 9: a fault with no trail cannot be ruled out.)
5. **A hard deadline passed without a run.** The `manage` series ends at 15:25. Positions past their flat-by were
   still open after its last run, and nothing ran again until a person did it by hand.
6. **Recovery needed a person.** V1 has a correct late-fill rule, but nothing triggered it when the network came back.

### 3. What V1 got right (keep these in V2)
- The late-check rule: a stop, target or flat-by missed while the PC was blind is settled from the bars, at the price
  and time it would have happened (V1 spec 030 (7)), never at the price when the check finally ran.
- One unreadable stock never stopped the rest (V1 rule 19), and the swing book named every unchecked position.
- The evening job's freshness and planning-coverage checks caught nothing missing afterwards, because they count keys
  (V1 rules 4 and 10).

### 4. Proposed requirements for V2 (for the Mac to place; the user decides each in review)
1. **Connectivity is a check of its own.** Before a job's data work, V2 makes one cheap call that tells "no network"
   (name lookup or connection fails for every host) from "one source is down" (one host refuses). The job's status,
   its message and the source-health flag say which, in plain words. A health flag is only ever set by a call that
   just succeeded, never carried over from the login.
2. **A run that read nothing is a failed run.** Any job whose required reads all failed ends with a non-zero status
   and an entry in the data-issues register (V2's register, design 7.1 of swing-plans), and the entry stays open
   until a passing run closes it. "Fetched 0 of N" never sits next to a verdict like "no setup" or "no trade"; the
   verdict reads "not checked: no data" instead.
3. **Track how long each open position has gone unchecked.** For each open paper position, V2 records when its stop
   and target were last checked against fresh bars. A position past its deadline (the intraday flat-by, a swing exit
   date) and still open with no successful check is shown as OVERDUE wherever the book is shown, and V2 does not end
   the day while one remains.
4. **Catch up automatically when the network returns.** When a connectivity check passes after a failed one, V2 runs
   the missed position checks at once (stops, targets, flat-by, time exits), settled from the bars by the late-check
   rule in section 3, without waiting for the next scheduled run or a person. After the session ends, a run repeats
   until every position due to close that day is settled or recorded as unsettled, rather than the series simply
   stopping at a fixed time.
5. **Raise the alarm locally when the push channel is down.** If a push cannot be sent, V2 queues it, shows a local
   alert on the PC (a toast or similar) and sends the queued pushes, oldest first, once the network returns, marked as
   late. One push says when the outage began and ended and what was left unchecked meanwhile.
6. **Real money never depends on the PC's poll.** Before any live trade, its protective stop and its exit (intraday
   square-off, swing stop as a GTT or SL-M order) rest at the broker, so a PC or network outage cannot leave a live
   position unprotected. V2's paper fills may follow the PC's poll; its live design may not. This is already a V1
   rule (paper trades run as real: stops, GTTs and the flat-by in place on every trade); the outage shows why.
7. **Test the outage itself.** V2's tests include a session where every network read fails from mid-morning until
   after the close, with open intraday and swing paper positions, built in the shape the real code writes (V1 rule
   17). The test fails on code without points 2 to 4 (V1 rule 18), and checks: non-zero job status, an open data
   issue, the OVERDUE flag, no "no setup" verdict over zero charts, and the automatic catch-up closing the intraday
   positions at the flat-by bar once the network returns.

### 5. The never-again lesson, in one line
A job that could not see the market must say so, loudly, and must catch up by itself when it can see again. A quiet
exit code 0 over zero reads is the worst status a trading tool can give.

### 6. V1's side
V1 is frozen (bug fixes only). Its three alarm faults (section 2, items 1 to 3) are bug fixes the user may ask for on
the PC; this note does not wait on them. The PC will send a short note if V1 gets the fix, so V2 can copy its test.

## F. The user's decisions behind this work

- 26 Nov 2026: no by-hand trade flow is built ("i wont be having time to place 10 orders manually"); `swing-plans` is re-scoped to the groundwork V2's own paper trades write into, plus a mirror of V1's paper trades compared each evening; the Mac builds everything; Slice 2's paperwork may start; the handoff repo stays public (notes and cut fixtures only).
- 26 Nov 2026, 22:42 (on the Mac): "hold" on promoting the first-built migration 3. Its condition was met at `swing-plans` M.1, and the promote ran on 27 Nov (A.2).
- 27 Nov 2026 (on the Mac, 08:50): the dated lists move to 30 Jun 2027; the evening book copy becomes a scheduled job later; the mirror may name a "V1 rule" difference (V1's figures never enter V2's charges, P&L or R); mirrored alerts push one by one; Slice 2's first picks re-write V1's best-supported rules; AR-12 changes for paper only and V2 takes over V1's research loop.
- 27 Nov 2026 (on the PC): V1's paper settings' numbers may be shown here; "all permissions" to send what the Mac needs (credentials, the profile's values and the theses stay out); step 6 run; the LAURUSLABS card discarded and the trade closed; a built discard asked for, then built by the Mac as task 2.5 (B.2).
