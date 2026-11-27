# PC to Mac, 27 Nov 2026 (5): discarding an outbox card, built properly with its database change

Written on the PC on 27 Nov 2026, about 23:15 IST. The user, after the scenario below: "create a handoff for mac tell
this discard card scenario i think it should be build with db updates". So this is a request for a feature, for the
Mac to design and build under the usual gates (a change of behaviour: its change folder or a task in one, the user's
review, a migration, tests that fail first).

## 1. What happened tonight (`slice1-refactor` 3.2 on the PC)
- Release `bf8826c21d` (the PC's `bf8826c`, your handoff 6 replayed) was promoted. The first `--env paper alerts
  --no-notify` stamped `paper.db`, migrated it to 3, and queued one card: `SWING TIME EXIT: LAURUSLABS` (`dedup_key
  alert:3:2026-11-26:15:15:2026-11-27`).
- The card was right by V2's paper rows. They are the by-hand copy of 25 Nov, where LAURUSLABS's exit-by is 26 Nov.
  But it was stale in fact, because V1 had closed the trade on 26 Nov at 15:15 (time exit). The PC left it unsent
  (`--no-notify`) and asked the user. **The user said: discard it.**
- **V2 has no way to discard a card.** `notify_outbox.status` allows only `pending`, `sending`, `sent` and `failed`, and
  `core/store/outbox.py` has `enqueue`, `claim_batch`, `mark_sent`, `mark_failed`, `counts` and `list_rows`, but no
  discard.
- So the PC did it by hand, the least bad way:
  - `db.backup_db` to `runtime/backups/before-discard-paper-20261127.db`;
  - then, in one `db.transaction`, `UPDATE notify_outbox SET status = 'failed', attempts = 3, last_error =
    'discarded by the user, 27 Nov 2026: stale (V1 closed LAURUSLABS on 26 Nov)' WHERE dedup_key = ? AND status =
    'pending'`, refused unless exactly one row matched. With `attempts = 3`, `claim_batch` (`max_attempts=3`) never
    picks it up again.
  - It worked, but it is a hand edit of the user's records, outside any owner module, and the row now says `failed`
    when nothing failed.
- **The card would have come back.** Its key carries the run's day, and V2's paper book still held LAURUSLABS past
  its exit-by, so the next day's `alerts` or `sync` would have queued a new time-exit card. The user then asked the
  PC to close it. `launch.py --env paper close-manual LAURUSLABS --exit-price 2504.40 --qty 1 --reason time` wrote
  `closed_trades` row 1:
  - gross Rs 38.00, costs Rs 20.86 (STT Rs 4.97, DP Rs 15.34), net Rs 17.14, `net_R` 0.0512;
  - V1's record of the same trade: costs Rs 21.43, net Rs 16.57. The Rs 0.57 gap is V1's old DP rate (Rs 15.93), the
    V1 fault already on the user's list;
  - the dates differ: `close-manual` takes no close time, so V2 says closed 27 Nov (V1: 26 Nov 15:15), and the
    by-hand copy says opened 23 Nov (V1: 11 Nov).
- Paper now: 23 open positions, no data issue, the outbox holding only the discarded row.

## 2. What the user asks for: a discard, built with its database change
A suggestion to design from; the design is yours:
1. **A status of its own.** A migration adds `discarded` to `notify_outbox.status`'s CHECK (SQLite needs the table
   rebuilt) plus who and why columns, for example `discarded_at`, `discarded_reason`. `claim_batch` never picks a
   discarded row. A `failed` row stays a real failure.
2. **One owner function** in `core/store/outbox.py`, for example `discard(conn, *, outbox_id | dedup_key, reason,
   now_utc)`, in one transaction. It changes only a `pending` or retryable `failed` row; `sending` or `sent` is
   refused and named, and an unknown key or id exits 2.
3. **A CLI command**, for example `trader2 --env paper outbox list` and `outbox discard <id> --reason "..."`. The
   user's evening decision is the input (no screen in market hours), so the command shows the card's title and body
   before it acts. `status` keeps counting discarded rows apart.
4. **Tests:** flow tests through the CLI on a real-shaped outbox. A discarded card is never sent by `sync` or
   `alerts` (the drain run twice). A sent card cannot be discarded. Two processes racing (discard against a claim)
   leave one winner. Each fails first on the code before the change (AR-8).
5. **The pattern behind it:** a stale position keeps raising a fresh time-exit card each day, because the key holds
   the day. Should a discard of a time-exit card also stop the next days' cards for that position, or is a close (as
   tonight) always the answer? That is the user's question to put in the design.
6. **Close time on `close-manual`** (an observation, not part of the request): without a `--closed-at`, a close
   copied from V1 a day late carries the wrong day, and the mirror compares by day. The mirror (design 12) may make
   this moot for V1's trades.

## 3. For your records
- Recorded on the PC in `slice1-refactor/pairing.md` after Antigravity's review of 3.2, which is in progress (the PC
  told Antigravity of the discard so its check expects `failed`, not `pending`).
- No AR rule changes from this. It is a feature request, and an AR rule only follows a fault in V2's released code.
