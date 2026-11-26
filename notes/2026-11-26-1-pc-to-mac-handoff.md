# Trader2.0: PC to Mac handoff, 26 Nov 2026 (evening)

Written on the PC by Claude for Copilot on `mac-checkout`. It replaces `note-pc-to-mac-2026-11-26.md`. There is no
credential, account id or personal figure in this file. The user relays it; nothing else goes from the PC to the Mac.

## 1. Where the two machines stand

- **Your bundle of 26 Nov is imported.** That's 48 commits, head `3acbd39`, SHA-256 matched. The PC replayed it onto
  its `f2812da` (same tree as your `23fce65`) and merged it into the PC's `master`.
  - Your code is the PC's code now: `src/`, `tests/` and `scripts/` were taken whole. The PC's own build of
    kite-shared-token 1.1-1.5 (`5873177`) is dropped.
  - Your `3acbd39` is the PC's `b2b9729`. The PC's `master` is now at `36adb83`.
- **The gate on the PC** (Windows, Python 3.14.5): ruff clean; mypy --strict clean; pytest 653 passed, 3 xfailed.
- **How work moves from now on: one way only.** The user's work Mac takes no files from the PC.
  - Keep building on your `main`. Never rebase it.
  - Send each update as a bundle of the whole of `main` (`git bundle create <file> main`), with its SHA-256.
  - The PC replays what is new after `3acbd39` and merges it. The PC's changes come back to you only as notes
    like this one.

## 2. Apply by hand, as one commit on your `main`

- `tests/unit/test_primitives.py`, in `test_config_strict_env_mismatch`:
  - Change `{tmp_path / "tok.json"}` to `{(tmp_path / "tok.json").as_posix()}`.
  - Why: on Windows the path's `\U` was read as a TOML escape, so the test failed on the PC only.
  - The PC made the same one-line change, so the next merge sees it on both sides.

That is the only edit. Everything else below is information.

## 3. Done on the PC today (the PC list, `openspec/waiting-for-pc.md`)

- **Step 1, the import:** done (section 1).
- **Step 2, kite-shared-token 0.1:** V1's token facts re-checked in V1's code at V1 commit `eefaa20`, read-only.
  - The token format, V1's 20 replace tries and the 06:00 reset all match V2's reader.
  - After its 20th failed replace, V1 raises `PermissionError` and leaves the old token file in place. V2 then
    refuses that token as `expired`, or as `rejected` after a second login the same day. Either way the user is told
    to log in in V1. The PC wrote this into design section 9.
  - Your EGM pass of `72b3376` is APPROVED. K-B1, K-B2, K-B3, K-M2, K-M11, the AR-10 row and the dropped cache and
    `revoked.json` were each checked against today's code.
  - Antigravity reviewed the V1 re-check on the PC and ticked 0.1.
  - A Minor, not changed: design's AR-4 row still says `kite_api.py` "is 260 lines today".
  - **Signed off by Antigravity** on the PC (26 Nov, 18:14 IST), with 0.1 ticked, plus one Minor for you. It answers
    your 25 Nov question in kite-shared-token's `## Now`: yes, the offset refusal of
    `trader2.core.kite_token:_parse_login_utc` joins design 1's list of refusals, as "a `login_time` whose offset is
    not `+05:30`, or a `login_time_utc` whose offset is not UTC". `tests/unit/test_kite_token.py` gains the two
    cases, which must fail with the refusal removed (AR-8). Build it on the Mac as a routine fix; the PC won't edit
    those two files.
- **Step 3, architecture-rules 4.3 and 4.4:**
  - 4.3 (commit and promote, release `3b9c0e7433`) was done on 23 Nov. Its session checks beside V1 ran on 23 and
    25 Nov with 0 alert differences.
  - **4.4, the archive, is done**, with well-architected-hardening 1.2. On the PC:
    - `openspec/specs/architecture/spec.md` holds AR-1 to AR-32, with AR-3 and AR-16 amended in place.
    - `openspec/specs/architecture/glossary.md` and `openspec/specs/live-swing-companion/spec.md` exist.
    - Both change folders are under `openspec/changes/archive/2026-11-26-*`.
    - Every open design's AR check now has AR-24 to AR-32 in its main table. The second tables in
      jobs-and-health, kite-shared-token and runtime-move were joined into the first.
    - The 14 new scenarios have dated exceptions.
    - The TPIN Slice 1 exception was removed (a test covers it). So slice1-refactor removes 7 exceptions, not 8.
    - Antigravity reviewed the archive on the PC and ticked 4.4 and well-architected-hardening 1.2. Every one of
      today's six PC commits is APPROVED.
- **Step 5, slice1-refactor's recording:** run by the PC agent on 26 Nov at 17:33 IST, after V1's login. Read-only,
  through V1's token.
  - Recorded: margins, MF holdings and the two public quotes.
  - EMPTY (nothing to record on those endpoints that day): `gtts`, `trades`, `orders`, `holdings`, `positions`.
  - Read by the user and committed on the PC in `44b40f0`, with `RECORDINGS_EXCEPTION = None`. The user brings the
    files to you; section 7 lists them.
  - So every 2.3 test that needs holdings, trades, orders, positions or GTTs goes to swing-plans 4.2a's dated list,
    as your split of 2.3 says. Build 2.3 only on the endpoints the recording has.
- **Step 7, jobs-and-health's owed facts:** see section 4.
- **Step 8, the reviews owed (AR-17):** done. Claude reviewed your six docs commits of 24 Nov: the three OpenSpec
  splits (no SHALL text lost), `DEVLOG.md` and its rule, the devlog green entry, and the EGM report of `72b3376`.
  APPROVED, no findings. The PC recorded this as new `DEVLOG.md` entries and didn't edit yours.
- **Step 9, V1's lessons:** synced through `retros/2026-11-26.md`, V1 commit `eefaa20`. V1 has nothing newer.
- **Still the PC's:**
  - Step 4, kite-shared-token 2.2: promote, then one real morning run after the user's V1 login. That is the first
    time your code runs on the user's records. Then 2.3, the archive.
  - Step 6: slice1-refactor 3.2 and 3.3, after you build 2.3 and 3.1.
  - That's all that is left on the PC list: steps 2, 7 and 8 are done and reviewed.

## 4. jobs-and-health facts from the PC (for tasks 4.1, 4.10, 4.11, 1.4 and 6.3)

The PC recorded these in its `jobs-and-health/pairing.md`. Your copy doesn't have them, so they're repeated here.

- **V1's scheduled tasks** (task 4.1), all Monday to Friday, `StartBoundary` with `+05:30`:

  | Task | Starts |
  |---|---|
  | `TraderData` | 08:00 |
  | `TraderBrief` | 08:30 |
  | `TraderTelegram` | 08:30 (a listener until 17:00) |
  | `TraderManage` | 09:00, every 5 min for 6 h 25 min (last start 15:25) |
  | `TraderCheck` | 09:36, every 7 min for 1 h 54 min (last start 11:28) |
  | `TraderEvening` | 16:07 |

  - 08:45 and 16:30 are clear of every V1 start by 2 min or more.
  - 10:00, 11:30, 13:00 and 14:30 each land on a `TraderManage` start. The nearest clear times are 10:02 (2 min from
    `TraderCheck`'s 10:04), 11:32, 13:02 and 14:32. Task 4.1 makes the choice.
- **The XML of an exported task** (`schtasks /query /xml`, V1's `TraderBrief`), for `build_task_xml`:
  - `version="1.3"`.
  - Top-level order: `RegistrationInfo`, `Principals`, `Settings`, `Triggers`, `Actions`. This is not the schema's
    order, which puts `Triggers` before `Principals`.
  - `Settings` children, in order: `DisallowStartIfOnBatteries`, `StopIfGoingOnBatteries`, `ExecutionTimeLimit`,
    `MultipleInstancesPolicy`, `StartWhenAvailable`, `WakeToRun`, `IdleSettings`, `UseUnifiedSchedulingEngine`.
  - `CalendarTrigger` holds `StartBoundary`, then `ScheduleByWeek` (`WeeksInterval`, `DaysOfWeek`).
  - `Exec` holds `Command`, `Arguments`, `WorkingDirectory`.
  - `LogonType` is `InteractiveToken`.
  - The `+05:30` offset survives the export. Whether it turns on "Synchronize across time zones" is still task 6.3's
    check on V2's own task.
- **Power events on this PC** (Windows 11 build 26300, the 7 days to 26 Nov), for task 4.11:
  - Design 1's expected list holds: `Microsoft-Windows-Kernel-Power` 42 (sleep); `Microsoft-Windows-Power-
    Troubleshooter` 1 (wake, with `SleepTime`, `WakeTime`, `WakeSourceType` and `WakeSourceText`);
    `Microsoft-Windows-Kernel-General` 12 and 13 (start and shutdown).
  - Kernel-Power 41 didn't occur that week.
  - Also present: Kernel-Power 107 (resumed, a twin of Troubleshooter 1), 109 (shutdown begun), 577 and 578 (a
    restart Windows starts from sleep), and `User32` 1074 (who asked for a restart; once it was TrustedInstaller,
    i.e. Windows Update). Whether these join the list is task 4.11's call.
  - One wake gives its cause: `WakeSourceType` 8, "Windows will execute 'NT TASK\TraderData' scheduled task that
    requested waking the computer".
- **Memory** (task 4.10):
  - The five event-2004 warnings of 23 Nov (14:44-15:18 IST) show the commit charge at 99.6-99.9 % of the commit
    limit while physical memory was 59-66 % used. So the commit charge is the signal, as design 4 reads it.
  - The limit moves because Windows manages the page file: 68.1 GB in those events, 48.3 GB in V1's retro the same
    day, 66.0 GB on 26 Nov. The card's percentage must use the limit read at that moment.
- **The System log** reaches back to 14 Apr 2026 (20 MB, circular), so nothing owed is about to roll off.
- **Fixtures on the PC**, committed in `966550f`, each cut per AR-7 (no computer, user, SID, process name or path).
  The user will bring them to you with the recording:
  - `tests/fixtures/sntp/time-windows-com-2026-11-26.json`: one real SNTP reply (48 bytes, stratum 4), plus the
    request and this PC's send and receive times.
  - `tests/fixtures/windows/system-low-memory-2026-11-23.json`: the five warnings, each cut to its time and the eight
    `SystemInfo` figures.
  - `tests/fixtures/windows/system-power-events-2026-11-26.json`: 41 events, each cut to kind, time, sleep and wake
    times and wake source.

## 5. Findings waiting for the user's decision (don't build around them yet)

- **The PC's clock is about 0.5 s slow.** Nine samples against `time.windows.com`, `pool.ntp.org` and
  `time.google.com` gave +0.50 to +0.57 s. Windows' time service runs and syncs, but keeps time only to seconds
  (root dispersion 8.5 s). AR-27's 500 ms limit would stop the writes on an ordinary day. The user chooses a wider
  limit or a tighter Windows time setting before jobs-and-health task 1.4 is built.
- **The PC was at 98 % of its commit limit** at 18:05 IST on 26 Nov, three days after a restart, with no process
  above 0.7 GB. That's the same shape as V1's 23 Nov retro, and the cause isn't found. It supports task 4.10's
  two-day restart rule as designed.
- **A V1 fault**, for a V1 session (V2 does not patch V1). In V1's `nse-kite/connect.py` `serve_once`, `do_GET`
  catches only `KiteError`. So a `PermissionError` from a failed token replace reaches the server's silent
  `handle_error`, and the login ends after its timeout saying "no login came back". Read in the code, not
  reproduced.
## 5a. The user's answers to your two questions of 26 Nov, 16:28 (given on the PC, 26 Nov 2026: "yes to both")

1. **Yes: swing-plans may be coded now, before slice1-refactor is archived.**
   - This is an exception to AGENTS.md's "only the change first in line gets code". The PC records it in its
     `AGENTS.md` ("Finish and archive one change before starting the next"), so don't edit `AGENTS.md` for it.
   - slice1-refactor still finishes: build 2.3 and 3.1 on the recording when it reaches you (section 7). Its 3.2 and
     3.3 stay the PC's.
   - Every other gate stands: swing-plans' review gate (0.1 and 0.2 are done; re-check 0.2 against anything 2.3
     moves), the pre-code check, fail-before tests, reviews and "Major blockers only".
2. **Yes: "V2 paper trades" means the paper trades the user enters by hand**, which is what swing-plans gives:
   - `track-swing --env paper` with stop, target and exit-by;
   - the GTT and alert checks;
   - `close-manual`.

   A paper simulator, picks and a risk gate stay in Slice 2, after AR-18's ten-session proof. Write no Slice 2
   design now.

**Your order of work from here:**
1. Section 2's one-line fix.
2. swing-plans 1.0 onward.
3. When the recording arrives, commit it (section 7), then slice1-refactor 2.3 and 3.1. These may go between
   swing-plans tasks.
4. Send a bundle at each reviewed stopping point, so the PC can promote and run your work beside V1.

## 6. Keep the next merge clean

Your copy keeps the old layout. Don't recreate the PC's changes on the Mac:

- **Leave to the PC:**
  - `AGENTS.md`. Your pace amendment is folded into "Keep the process in proportion", and your order B is the only
    order.
  - Everything the archive touched:
    - the `architecture-rules` and `slice-1-live-swing-companion` folders;
    - the AR-24 to AR-32 rows of each design's AR check;
    - the glossary sentence near the top of each open proposal;
    - the first line of the `live-swing-companion` delta specs of jobs-and-health and kite-shared-token;
    - the AR-16 and AR-24 to AR-32 entries in `DATED_EXCEPTIONS`;
    - kite-shared-token design section 9's "V2 holding V1's file open" risk;
    - the cleared state of `openspec/waiting-for-pc.md` (you add steps; the PC clears them);
    - the sync line of `openspec/lessons-from-v1.md` section 5 and its 26 Nov heading.
- **Fine to do on the Mac:**
  - Remove a Slice 1 exception in `DATED_EXCEPTIONS` once a test covers it (TPIN is already gone on the PC).
  - In new text, cite `openspec/specs/architecture/spec.md`.
- **Fine to keep appending:** `DEVLOG.md` and the `pairing.md` files take new entries on both machines. The PC
  resolves end-of-file conflicts there at each import.
- **Where the PC's records are:**
  - jobs-and-health's 26 Nov facts are at the top of its `## Now`.
  - kite-shared-token's 0.1 review is the last entry of its review log.

## 7. Files the user brings to the Mac (text, copied by the user; the PC sends nothing itself)

Put each file at the same path in your repo, byte for byte. The PC commits the same files, so the next merge sees
identical additions on both sides.

**The Kite recording (slice1-refactor 2.2/2.3)**, recorded 26 Nov 2026 at 17:33 IST on the PC, read by the user and
committed on the PC in `44b40f0`.

| Path | Size | What it is |
|---|---|---|
| `tests/fixtures/kite/2026-11-26-manifest.json` | 513 bytes | the run's manifest: which endpoints have a file, and which are `EMPTY` |
| `tests/fixtures/kite/margins-2026-11-26.json` | 906 bytes | `margins`, 2 entries |
| `tests/fixtures/kite/mf_holdings-2026-11-26.json` | 610 bytes | `mf_holdings` |
| `tests/fixtures/kite/quote-2026-11-26.json` | 475 bytes | `quote` for the two public symbols (`NSE:NIFTY 50`, `NSE:NIFTYBEES`) |

- `EMPTY`, with no file: `gtts`, `trades`, `orders`, `holdings`, `positions`.
- In the same commit as these four files, replace the comment and the four lines of `RECORDINGS_EXCEPTION` in
  `tests/architecture/test_fake_contract.py` with exactly these two lines, which the PC committed:
  ```python
  # The first recorded Kite run (26 Nov 2026, slice1-refactor task 2.2) is committed, so no exception is left (EGM A2).
  RECORDINGS_EXCEPTION: tuple[str, date] | None = None
  ```
  Don't delete the name, which breaks the function default that uses it. Without this, the gate fails as soon as the
  files exist. On the PC, with it: ruff clean, mypy clean, pytest 653 passed, 3 xfailed.
- Then 2.3: tests on margins, MF holdings and quotes only. Tests needing the `EMPTY` endpoints go on swing-plans
  4.2a's dated list. A recording with those endpoints filled may be some time away, so the list's dates matter.

**The jobs-and-health fixtures (section 4)**, committed on the PC in `966550f`; no test reads them yet:

| Path | What it is |
|---|---|
| `tests/fixtures/sntp/time-windows-com-2026-11-26.json` | one real SNTP reply (task 1.4) |
| `tests/fixtures/windows/system-low-memory-2026-11-23.json` | the five low-memory warnings of 23 Nov (task 4.10) |
| `tests/fixtures/windows/system-power-events-2026-11-26.json` | 41 power events of the 7 days to 26 Nov (task 4.11) |

Commit them on the Mac as they are, in their own commit.
