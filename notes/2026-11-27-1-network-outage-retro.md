# Trader2.0: PC to Mac, 27 Nov 2026: retro of a market-hours network outage in V1, for V2's design

Written on the PC by Claude for the Mac, at the user's request (27 Nov 2026: "write a retro for V2 to cover these
scenarios"). It adds to the 26 Nov notes and overrides nothing in them. It is a lesson for V2's design, not a task
list: each point under section 4 is a proposed requirement for the Mac to place in the right change folder (or a new
one) and for the user to decide in that change's review. No credential, account id or personal figure here.

## 1. What happened (V1, Fri 27 Nov 2026, paper only)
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

## 2. What V1 got wrong (verified in that day's run log and report)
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

## 3. What V1 got right (keep these in V2)
- The late-check rule: a stop, target or flat-by missed while the PC was blind is settled from the bars, at the price
  and time it would have happened (V1 spec 030 (7)), never at the price when the check finally ran.
- One unreadable stock never stopped the rest (V1 rule 19), and the swing book named every unchecked position.
- The evening job's freshness and planning-coverage checks caught nothing missing afterwards, because they count keys
  (V1 rules 4 and 10).

## 4. Proposed requirements for V2 (for the Mac to place; the user decides each in review)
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

## 5. The never-again lesson, in one line
A job that could not see the market must say so, loudly, and must catch up by itself when it can see again. A quiet
exit code 0 over zero reads is the worst status a trading tool can give.

## 6. V1's side
V1 is frozen (bug fixes only). Its three alarm faults (section 2, items 1 to 3) are bug fixes the user may ask for on
the PC; this note does not wait on them. The PC will send a short note if V1 gets the fix, so V2 can copy its test.
