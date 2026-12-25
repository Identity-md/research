# Tessera Job 3 R3: independent review of the frozen commit

Target: `https://github.com/khaed1/Tessera`, branch `feature/job3-persistence` at `cd1c0915fc4705379761d9e5e1984fb41fa32830`. Reference: `feature/job3-r2-reviewed` at `b3e7a696d0e1731d71d5875dcbfa68f1728f1133` (R2).

## 1. Result

**No Critical and no High finding. Two Medium findings, both already present in R2 and not introduced by R3. Eight Low findings.** The R3 change does what it set out to do: a connection loss that raises an error no longer ends the process, reaches the caller as `unavailable`, and the pool recovers. It does not cover a connection that goes silent without an error (F1).

| Area | Verdict |
|---|---|
| 1. PostgreSQL connection loss (`pg-client.ts`) | **Pass for every loss that raises an error** (idle-in-transaction timeout, termination, restart, loss at COMMIT and ROLLBACK, pool reuse, listener cleanup, SQLSTATE routing). **Fails for a silent connection** (F1, Medium, inherited). Also F2 (Medium, inherited), F3 and F7 (Low). |
| 2. Real PostgreSQL integration and concurrency | **Pass.** The dedicated `test/postgres` cases do exercise lock waits, a snapshot read beside a writer and a real 40001. No lost update and no partial operation in any schedule run, including 12,500 randomised writes under backend kills. One Low test gap (F8). |
| 3. Validated write path | **Pass.** All ten Job 2 rejection kinds reach the caller against stored data and leave no rows or events. The cap and the work budget hold. One Low counting defect (F4) and one Low documentation gap (F5). |
| 4. New check order | **Pass, with intended caller-visible changes.** Replay and idempotency hold, also across an R2-to-R3 upgrade. A fresh reference can now get `invalid` where R2 returned `conflict`; the retry guide does not say so (F6, Low). |
| 5. Other High or Medium | **None beyond F1 and F2.** Two more Low (F9, F10). |

| ID | Rank | Finding | Origin | Evidence ran on | Fix |
|---|---|---|---|---|---|
| F1 | Medium | A silent connection keeps its lease with no deadline: writer lock, pool and `close()` stay blocked | R2 and R3 | 16.15 (R3, R2), 18.7 (R3) | suggested, untested |
| F2 | Medium | `Store.transact` discards a callback's own throw after a deadlock and commits on retry | R2 and R3 | 17.12 (R3, R2), 18.7 | tested diff |
| F3 | Low | SQLSTATE dropped when the lease dies after the last statement, before COMMIT | R3 fix incomplete | 17.12, 18.7 | tested diff |
| F4 | Low | `maxValidationRecords` miscounts mixed missing references; the result depends on record order | R2 accounting; R3 order exposes it | 17.12 (R3, R2) | tested diff |
| F5 | Low | `workLimit` guidance omits the one-step minimum and the second error shape | R2 behaviour; R3 wording | 17.12 | docs |
| F6 | Low | Retry guide still promises `conflict` for duplicate and stale writes | R3 | 17.12, PGlite | docs |
| F7 | Low | A failed receipt lookup replaces the write's SQLSTATE | R2 and R3 | 18.7 | suggested |
| F8 | Low | Tests: the live retry case bypasses `store.transact`; the validation helper asserts status only | R2 and R3 | static; 17.12, 18.7 | tests |
| F9 | Low | `status()` can reject with `unavailable`; the lookup type has no such member | R2 and R3 | 16.15 | docs or variant |
| F10 | Low | A multi-command `query` returns `rows: undefined` | R2 and R3 | simulated, server none | hardening |

How this was produced. Thirty-three review items ran, one machine each, over five planning rounds; 21 ran probes on a native PostgreSQL server (16.15, 17.12 or 18.7), 6 were static or used the embedded PGlite engine, and 6 could not start a server and are reported as gaps, not evidence. The writer of this report ran no probe: every figure below is taken from a named item result (index in Appendix C). Nothing was committed to Tessera, no fix was applied, and the goal has no repository of its own (trunk: none). Three proposed fixes are attached as diffs in Appendix A, not applied.

## 2. Target, provenance and independence

| Ref | Commit | Tree | Parent |
|---|---|---|---|
| R3 `feature/job3-persistence` | `cd1c0915fc4705379761d9e5e1984fb41fa32830` | `9ca1be6c7976308dd831571344dd28d816995e37` | `34bfc5c81cf56fcc99a0508f33a87253b84b21ee` |
| R2 `feature/job3-r2-reviewed` | `b3e7a696d0e1731d71d5875dcbfa68f1728f1133` | `1ff659ec00c25202d5255d904b6e12c9c1df4273` | `34bfc5c81cf56fcc99a0508f33a87253b84b21ee` |

- **Both confirmed.** Commit, tree and parent were resolved with Git by the source gate, by a second provenance item and again by every reviewer before reviewing. The orchestrating seat re-read the remote in round 3: both branches still pointed at these commits.
- R2 and R3 are siblings (same sole parent), so `git diff b3e7a69 cd1c091` is a tree diff: **6 files, +154/−11**: `docs/persistence/README.md` (+7/−4), `docs/persistence/limits.md` (+20), `src/persistence/operations.ts` (+18/−1), `src/persistence/pg-client.ts` (+26/−4), `test/pg-client.test.mjs` (+30/−2), `test/support/persistence/validation-writes.mjs` (+53). Unchanged: `validation.ts`, `postgres/sql.ts`, `postgres/index.ts`, `contracts.ts`, `test/postgres/*`.
- **Independence rests on declarations.** Every reviewer states they wrote none of R3. Git cannot confirm this: both commits carry a shared unsigned identity (`IdentityMD contributor <contributor@identitymd.invalid>`). The R2 report's author says they wrote the R3 change; nothing ties that person to, or excludes them from, a reviewer seat.
- **Unexplained source flags.** The network's re-read of cited sources flagged three items (`manifest`, `provenance`, `r3-stall-live-pg16/finalize`) without saying which source failed or why. Pins, trees and the diff shape do not depend on them (every item re-derived those). The wording of the four out-of-scope limits (section 6) and the statement that the R2 report's appendix diff rebuilds the R3 tree rest on the two flagged items and are otherwise unconfirmed. The `finalize` stall observations are native measurements, corroborated in their main claims by `lock-pool` and both `bounds` items.
- Several items ran Node 22.23.4 or 24.22.0 rather than the pinned 24.21.0; each result states its versions. The vendored driver is pg 8.23.1 with pg-pool 3.14.0.

## 3. Probes and the PostgreSQL version each ran on

Native servers came from the published `@embedded-postgres/linux-x64` packages (`16.15.0-beta.19`, `17.12.0-beta.19`, `18.7.0-beta.19`); each item reports `SHOW server_version`. "PGlite" is the embedded engine (reports 16.4), server none. "Both builds" means R3 and R2.

| Item (batch/item) | Area | Ran on | What it ran |
|---|---|---|---|
| r3-source-gate/manifest; r3-source-corroboration/provenance | – | none (static) | pins, diff, exclusion definitions |
| r3-connection-review/lifecycle | 1 | 18.7 | idle-in-transaction timeout, restart during a query, lease accounting; listener handoff simulated |
| r3-connection-review/commit-rollback | 1 | 17.12 | nine loss modes at COMMIT and ROLLBACK |
| r3-connection-review/sqlstate-routing | 1 | 18.7, plus simulation | natural 40P01, timeouts, routing and exhaustion |
| r3-retry-adjudication/callback-veto | 1, 5 | 17.12, both builds | F2 through public `Store.transact` |
| r3-commit-loss-patch/saved-code | 1 | 17.12, R3 and patched R3 | nine cases around COMMIT; F3 fix |
| r3-veto-patch/retry-order | 1 | 17.12, R3 and patched R3 | F2 fix and regression files |
| r3-stalled-connection/silent-stall | 1 | static (16.15 answered `SHOW server_version` only) | F1 hypothesis |
| r3-stall-live-pg16/lock-pool, /finalize, /bounds | 1 | 16.15, both builds | F1 live: TCP relay (first two), paused driver socket (bounds) |
| r3-stall-live-pg18/bounds | 1 | 18.7, R3 only | F1 live: TCP relay, connection-string settings |
| r3-concurrency-review/test-coverage | 2 | 18.7 | audit of `test/postgres/*`; four own probes |
| r3-concurrency-review/atomicity | 2 | 16.15 | four hand-built schedules |
| r3-joint-validity-race/cross-subject | 2 | 18.7, both builds | 12 held schedules, 1,200 races |
| r3-search-rerun/pg16-a | 2 | 16.15, R3 | seeds 101–105, 6,000 calls, negative control |
| r3-search-rerun/pg18-a | 2 | 18.7, R3 | seeds 201–205, 6,500 calls, negative control |
| r3-validation-review/resource-limits | 3 | 17.12, both builds | cap and work-budget boundaries |
| r3-validation-review/stored-rejections | 3 | PGlite | ten kinds (superseded by the two native items below) |
| r3-live-rejections/relations, /cycles-budget | 3 | 17.12, both builds | six relation kinds; three cycle kinds and budget |
| r3-limit-adjudication/mixed-missing-cap | 3, 4 | 17.12, both builds | F4 |
| r3-cap-patch/shared-count | 3 | 17.12, memory, PGlite | F4 fix |
| r3-compatibility-review/replay-order | 4 | PGlite | paired 20-case matrix, replay |
| r3-native-upgrade/replay-after-reopen | 4 | 17.12, both builds | R2 process writes, R3 process replays |
| r3-compatibility-review/other-risks | 5 | PGlite, simulation | remaining hunks, F10 |
| **Did not run:** r3-interleaving-search/pg16, /pg18; r3-stall-live-pg18/lock-pool, /finalize; r3-search-rerun/pg17-a, /pg18-b | 1, 2 | no server | `initdb: error: cannot be run as root` (five items; nobody bypassed the check), or the worker's command layer refused the server start (pg18-b) |

Coverage by version: area 1 error-raising losses on 17.12 and 18.7, silent stall on 16.15 and 18.7; area 2 on 16.15 and 18.7 (no 17.12); areas 3 and 4 on 17.12 only.

## 4. Verdict per area

### Area 1: connection loss in `src/persistence/pg-client.ts`

| Case | Observed | Item, version |
|---|---|---|
| Idle-in-transaction timeout | With a later callback query: 25P03 surfaces, the store returns `unavailable` with `details.sqlstate` 25P03, the next transaction works. With no later query: still `unavailable` and recovery, but the SQLSTATE is dropped (F3). | lifecycle 18.7; sqlstate-routing 18.7; saved-code 17.12 |
| Termination during a query | 57P01 reaches the caller as `unavailable`; no unhandled error. Under load, 637 backends ended on 16.15 and 1,589 on 18.7 with every integrity check passing. | lifecycle 18.7; search 16.15, 18.7 |
| Server restart | Fast stop and restart during an in-flight `pg_sleep`, two cycles: 57P01, lease discarded, post-restart transactions succeed, `uncaughtExceptionMonitor` and `unhandledRejection` stayed empty. | lifecycle 18.7 only |
| Loss at COMMIT | Backend ended while COMMIT waits: 57P01, 0 rows. Socket cut while COMMIT waits: `unavailable`, status `unknown`, 0 rows at return; **the original can still commit later** (documented ambiguity) and the same-reference retry then replays with one insert. Reply lost after commit: read-back returns `succeeded`, `replayed=true`; if the read-back is cut too, `unavailable`, and a later status succeeds. A proxy cut 61 COMMITs under load with no violation. | commit-rollback 17.12; saved-code 17.12; search 18.7 |
| Loss at ROLLBACK | The original error survives (22012 stays `failed/integrity`; a thrown object keeps its identity), 0 rows, lease discarded; a trigger-raised 40001 at COMMIT still retries once to one commit when the ROLLBACK reply is lost. 184 ROLLBACK cuts under load, no violation. | commit-rollback 17.12; saved-code 17.12; search 18.7 |
| Pool reuse after a discard | Discarded lease is removed; the next transaction runs on another backend PID. 9 checkouts, one release each. Ten destroyed leases: ten discards, then two new PIDs. | lifecycle 18.7; saved-code 17.12; lock-pool 16.15 |
| Listener cleanup | Zero `error` listeners on the client when the lease is handed back in all nine COMMIT/ROLLBACK cases; the adapter removes its listener before `release`, and pg-pool attaches its idle listener at the start of release (late errors reached it in a simulation, server none). | saved-code 17.12; lifecycle 18.7 and simulation |
| SQLSTATE to retry and `unavailable` | Only 40001 and 40P01 retry (default 3 retries, 4 attempts), from `postgres/sql.ts:38-49`; classes 22, 23, 42 (not 42501), 54, XX001, XX002 give `integrity`; everything else `unavailable`, once, no retry; a rollback failure never changes the classification. Natural 40P01 retried on 17.12 and 18.7; natural 40001 retried through `store.transact` on 18.7; 1,190 store retries under load on 18.7. | sqlstate-routing 18.7; callback-veto 17.12; test-coverage 18.7; search 18.7 |
| Connection silent, no error | **Not handled** (F1). | 16.15, 18.7 |

Compared with R2: destroying a leased connection ends the R2 process with exit 1 (`Unhandled 'error' event`, "Connection terminated unexpectedly"); R3 discards and continues (lock-pool and finalize, 16.15). Not covered by any item: a cut during the WAL flush of COMMIT, a cut midway through a server-side ROLLBACK, a restart on 16.15 or 17.12.

### Area 2: real PostgreSQL integration and concurrency

**Do `test/postgres/*` exercise it?** Yes for the four dedicated cases (test-coverage, static plus 18.7):

- `test/postgres/concurrency.test.mjs:27-69`: two writers from the same head; requires one granted and one waiting lock in `pg_locks` before releasing the first; checks winner, stale loser, ledger, events and replay. A serial run cannot satisfy it.
- `:72-99`: a reader completes a dump while a writer holds uncommitted rows, then repeats the old dump after the writer commits (REPEATABLE READ snapshot).
- `:101-131`: a rollback unblocks a waiting writer, which sees zero counts and commits its own rows.
- `:133-208`: a real server 40001, two callbacks, distinct transaction IDs. It calls `inTransaction` directly under SERIALIZABLE with retry count 1, not `store.transact` (F8).
- The shared conformance "concurrency" cases (`test/support/persistence/conformance.mjs:219-281`) would also pass on a one-connection pool; alone they are not evidence of overlap.

**Can an interleaving lose an update or publish part of an operation?** None was found:

- 18.7 (test-coverage): blocker attribution through `pg_blocking_pids`, a pause between appends beside a snapshot reader, a forced 40001, and a natural 40001 through the default `store.transact`.
- 16.15 (atomicity): commit against a competing writer and reader; partial-append rollback; a real 40P01 after every row was staged, whose retry rechecked heads and returned `stale-revision`. 4 of 4.
- 18.7, both builds (cross-subject): two writes on different subjects, each valid alone, jointly a derivation cycle, a lineage cycle or a duplicate ID. 12 held schedules: the second writer waited on `tessera_lock` (1 holder, 1 waiter) and got `invalid-record` with the matching keyword. 1,200 unsynchronised races: 1,200 times exactly one success; no loser row in revisions, events or operations.
- Seeded search, frozen R3 only: three services on separate pools (`serializationRetries` 0, 1, 3), eight workers, a session ending random backends, seven checks per seed before and after an identical-retry phase (one receipt per success; no rows without a ledger entry; every ambiguous outcome wholly present or absent; one unforked chain per subject; dense event sequences; one ledger row per reference; `validateRecordSet` over everything stored).

| Seed | Server | Succeeded | Stale | Lock waits seen | Store retries | Backends ended | Checks 1–7 |
|---|---|---|---|---|---|---|---|
| 101, 102, 103, 104, 105 | 16.15 | 340, 369, 342, 346, 364 | 468, 442, 476, 487, 457 | 3629, 3963, 4071, 3852, 3846 | 0 | 124, 129, 134, 126, 124 | pass |
| 201, 202, 203, 204, 205 | 18.7 | 395, 369, 392, 341, 369 | 276, 265, 300, 287, 236 | 1564, 1533, 1524, 1524, 1575 | 246, 235, 215, 222, 272 | 318, 308, 302, 318, 343 | pass |

  6,000 calls on 16.15 (checks read through the public API) and 6,500 on 18.7 (raw tables in one REPEATABLE READ snapshot). All 1,131 identical retries on 16.15 agreed with what was stored, as did every one on 18.7. On 18.7 the 40P01 errors (1,878) were provoked by an outside session through the real deadlock detector; no deadlock the product causes on its own was seen.
- **Negative control.** With `LOCK TABLE tessera_lock IN EXCLUSIVE MODE` (`postgres/sql.ts:14`) removed in a scratch build, check 4 (forks) and check 7 (duplicate-id) fail on 16.15 seed 101 and on 18.7 seeds 201–203 (check 4: 5, 4, 1). So checks 4 and 7 are shown able to fail; checks 1, 2, 3, 5 and 6 passed in the control and are **unproven** by it. The primary keys alone do not prevent the write skew; the table lock does.

Limits: the 16.15 search saw no store retry, so it did not exercise the retry path; neither search saw a 40001 (expected under READ COMMITTED with one table lock); the first 18.7 run had a checker fault (28 false entries) that was fixed, and only the rerun counts; R2 was not searched; nothing ran on 17.12; bounded schedules are not a proof over all interleavings.

### Area 3: the validated write path (`validation.ts`, `operations.ts`)

| Job 2 kind | Native evidence, 17.12, R3 and R2 |
|---|---|
| duplicate-id (2 cases), dangling-reference (3), wrong-kind (4), wrong-subject (1), consistency (2), ambiguous-model (1) | relations: 13 cases per build; complete ordered issue arrays match; `invalid/invalid-record`; four tables identical before and after; the repaired write then succeeds under the rejected reference |
| predecessor-cycle, derivation-cycle, lineage-cycle (2), validation-budget-exceeded | cycles-budget: nine rejected attempts per build with exact paths; zero surviving changes; every positive control committed |

- **Rejected writes leave no rows or events:** also resource-limits (R3: 83 writes, 59 rejections; R2: 77 and 58; full-table comparison), mixed-missing-cap (84 attempts, six tables compared row by row), shared-count (43 rejections and 4 replays per build), and check 2 of both searches. There is no subscription API; events are the observable publication.
- **`maxValidationRecords`:** default 4096; closures of 4,095 and 4,096 succeed, 4,097 fails (resource-limits). No over-cap set was accepted anywhere. Defect in what is counted: F4.
- **Work budget:** collection and graph work share one allowance per attempt and the thresholds match source-derived step counts. It does not meter every SQL call or predecessor walk (static). The ten-million-step default was checked with a mock only. Documentation gap: F5.
- Caveats: three stored states (a predecessor cycle, a jointly cyclic lineage pair, a broken chain) had to be injected past `Operations`, so they show rejection when such history is read, not that public writes can create it. Issue paths index the expanded validation set, so an index can point past the request array (relations).

### Area 4: the new check order

R2: ledger, duplicate revision, stale head, set validation. R3 (`operations.ts:128-179`): request shape and authorization, committed-reference replay, then collection limits and any budget issue, then `revision-exists`, then `stale-revision`, then the remaining set issues, then append.

- **Replay and idempotency hold.** Exact replay returns the original receipt even with `maxValidationRecords=1` and `workLimit=1`; changed evidence, reversed records or another actor give `operation-ref-reused`; a revoked grant gives `denied` even on an exact retry (replay-after-reopen 17.12; replay-order PGlite).
- **Upgrade:** an R2 process wrote two operations and exited; an R3 process opened the same database with `migrate:false`. 36 write comparisons per build, exact receipts, all four tables unchanged (17.12).
- **Caller-visible changes, intended:** 12 of 20 paired results changed, every one from a rejection to another rejection; neither build accepted a mixed-invalid batch (PGlite). On 17.12 a duplicate or stale write under a fresh reference returns `invalid/limit-exceeded` on R3 where R2 returned `conflict`, once a limit is too tight. R3 also does validation reads before a conflict is detected, while other writers wait.
- **R2 callers:** the only caller in the repository that branches on `conflict` is `test/persistence-integration.test.mjs:87-100`; external consumers were not measured.
- Findings: F6, and the order-dependent half of F4.

### Area 5: anything else

No other High or Medium. Both runtime hunks and their callers were read (other-risks). Restore and archive do not run the new write checks; codecs and schema are unchanged. Two static notes were not confirmed by any run: the `completed` flag might stay true from an earlier attempt if a later attempt fails at opening (sqlstate-routing), and R3's earlier validation adds a read that can fail before a conflict is detected (replay-order).

## 5. Findings

Paths are in the frozen R3 tree unless marked R2.

### F1 · Medium · a silent connection keeps its lease with no deadline (inherited; M2 worse than documented)

**Where.** `src/persistence/pg-client.ts:11` (`new Pool({ connectionString })`, so pg-pool's default of 10 and no checkout timer), `:48` (`await pool.connect()`), `:56-60` (the R3 lease listener, which needs an `error` event), `:61-83` (BEGIN `:62`, COMMIT `:67`, ROLLBACK `:72`, all awaited before `release` in `finally` at `:83`). `src/persistence/operations.ts:209-229,261-274` ends only the caller's wait. `src/persistence/postgres/sql.ts:12-15`: every writer takes `tessera_lock`. `src/persistence/postgres/index.ts:382-405`: `close()` awaits running work. R2: `pg-client.ts:11,38-62`, `operations.ts:192-212,244-257`.

**Cause.** A connection that stays open and delivers nothing emits no error, so the query never settles and the lease is never released. The caller's timeout (default 30 s) does not cancel the work.

**Reproduction.** Put a TCP relay between the pool and PostgreSQL (or pause the driver's socket); forward one `records.create` up to the `LOCK TABLE tessera_lock IN EXCLUSIVE MODE` query, then hold both directions without closing either socket. Start a second writer on another pool. Probe source: Appendix B.

**Observed.**

- *lock-pool, 16.15, both builds, 14 cases.* Victim writes returned `timeout` at 0.50 s (set to 500 ms) or 30.009 s (default). The silent backend was `idle in transaction` holding a granted `ExclusiveLock` on `tessera_lock`; a healthy writer on **another pool** waited and succeeded at 2.04–2.09 s, only after the gate was lifted near 2.03 s. With the default deadline the lock was still held at 32 s. Ten silent leases: pool total/idle/queued 10/0/2, one lock holder and nine victims waiting; an eleventh write and a `store.read` got no connection. `store.close()` stayed pending in every case until intervention. Silence at connection startup cost one pool slot and blocked nobody else.
- *finalize, 16.15, both builds, 12 cases.* Reply withheld after the revision INSERT, after COMMIT or after ROLLBACK; caller `timeout` at 0.20 s (set to 200 ms); the lease was held at least 400 ms longer; status `pending`; an identical call returned `in-progress`. INSERT: writer lock held. COMMIT and ROLLBACK: no table lock, lease still held. After a silent COMMIT the rows were already visible and the retry replayed. **One** silent link plus nine more writes on the same store: ten timeouts, 10 acquisitions and 0 releases, 1 granted and 9 waiting locks, a read and `close()` unsettled; after resume all ten committed whole (20 revisions, 20 heads, 20 events, 10 receipts).
- *No partial publication:* 135–166 snapshots per case showed only 0/0/0/0 or 2/2/2/1 (finalize); lock-pool counts moved only by whole operations.
- *bounds, 16.15 (paused driver socket, R3 and R2) and 18.7 (TCP relay, R3):* one connection-string setting at a time.

| Setting | Silence after LOCK | Silence after COMMIT |
|---|---|---|
| none | caller `timeout`; lock and lease held until traffic resumed (still held at 31 s under the default); the write then committed | caller `timeout`; rows already visible; lease held until resume |
| `connect_timeout=1`; `keepalives=1&keepalives_idle=1` | ignored by the JS driver; as none | as none |
| `statement_timeout`, `lock_timeout` | applied, no effect (the backend is idle) | no effect |
| `idle_in_transaction_session_timeout` | server lock freed at 0.885–0.908 s (16.15, set 900 ms) and 0.486–0.51 s (18.7, set 500 ms); caller still `timeout`; lease held until resume, then discarded; nothing committed | no effect |
| `query_timeout=500` | `unavailable` at about 1.0 s, lease discarded. Server lock freed at about 1.0 s on 16.15, but held to 31.04 s on 18.7, where the relay kept the server leg open | `succeeded`, `replayed=true` at 1.0–1.2 s, lease discarded |

  No single setting bounds both the client lease and the server lock in both phases. No result carried a SQLSTATE.

**Worse than M2.** `docs/persistence/README.md:80-88` documents that the caller gives up and the write may still commit; that held exactly. Not documented: one silent writer blocks every other writer, on other pools too; ten starve reads; `close()` waits. Rated Medium rather than High because it needs a link that stays silent (no FIN or RST), nothing is lost or half-published, and work resumes when the link does.

**Smallest fix (no diff exists; not tested).** In `createPgSqlClient`, an optional lease deadline from BEGIN to COMMIT/ROLLBACK: on expiry destroy and discard the `PoolClient` once, do not await ROLLBACK on the silent socket, settle as `unavailable`, and keep the receipt read-back (`operations.ts:182-206`) for a deadline that fires at COMMIT. Set `connectionTimeoutMillis` on the pool. Until then, document `query_timeout` together with a server-side `idle_in_transaction_session_timeout` for the writer role; that pair was **not tested together**.

**Limits.** Unbounded duration is a code reading; the probes were bounded. Not tested: kernel-level packet loss, 17.12, R2 on 18.7, lock-pool and finalize cases on 18.7 (both items could not start a server).

### F2 · Medium · `Store.transact` discards a callback's own throw after a deadlock and commits on retry (inherited)

**Where.** `src/persistence/postgres/sql.ts:114-120` (in `inTransaction`, `:104-125`), byte-identical in R2 (same SHA-256). Contract: `src/persistence/contracts.ts:432-438`, any throw rolls back and is rethrown.

**Cause.** A retryable failure latched on the session is acted on before the callback's own throw is considered, even when the retry budget is zero.

**Reproduction (17.12, public `Store.transact`, both builds).** Seed one revision. Session B locks the head row and queues for `tessera_lock`; the store's callback then writes the next revision, closing a real deadlock (40P01). The callback catches the translated error and throws a different `Error("veto")`. Probe source: Appendix B.

| Case | Retries | Frozen R3 | Expected |
|---|---|---|---|
| distinct throw after 40P01 | 1 | callback runs twice, result `ok`, rows 2/1/2/2: a whole second operation committed | one run, the veto, rows 1/1/1/1 |
| distinct throw after 40P01 | 0 | one run, `unavailable` 40P01 instead of the veto | the veto |
| same error rethrown | 1 | two runs, `ok` (correct) | same |
| throw with no session failure | 1 | the veto (correct) | same |

Also reproduced on 18.7 (sqlstate-routing: two invocations and `ok`, counts read only). Two independent reproductions.

**Reach.** Direct users of the public `Store.transact` and `Store.read` (same runner). `Operations.write` never replaces the error, so the built-in write path is not affected.

**Smallest fix.** One guard inside the retryable branch (diff A.1, tested on 17.12): the distinct throw now gives one invocation and the exact veto at retries 1 and 0; same-error retry, swallow-and-return and a natural 40001 are unchanged; 312 tests pass, 0 fail, over 12 files; the new distinct-throw test fails on unpatched code. Behaviour change to announce: a callback that wraps the database error in a new object no longer gets a retry and must rethrow the original.

### F3 · Low · SQLSTATE dropped when the lease dies after the last statement, before COMMIT (R3 fix incomplete)

**Where.** `src/persistence/pg-client.ts:66-68`; the saved loss is substituted only for callback queries (`:22-38`).

**Reproduction.** In a write, after the last statement returns, end the backend from another session (57P01) or let `idle_in_transaction_session_timeout` fire (25P03), wait for the connection's end event, then let the callback return. COMMIT fails locally with an uncoded "not queryable" error. Expected `unavailable` with `details.sqlstate`; observed `unavailable` with none. 57P01 on 17.12 (commit-rollback), 25P03 on 18.7 (sqlstate-routing), both on 17.12 (saved-code). Zero rows, no retry, no false success, lease discarded, next transaction works: diagnostic only.

**Smallest fix.** One line after `active = false` (diff A.2, tested on 17.12): both codes restored on the store rejection and on the write result; the other seven cases unchanged; `test/pg-client.test.mjs` 24 pass and 2 fail unpatched, 26 pass patched. Residue: the message still says "the commit was not confirmed, so its outcome is unknown until it is read back" although COMMIT was never sent.

### F4 · Low · `maxValidationRecords` miscounts mixed missing references (R2 accounting; R3's order makes it visible)

**Where.** `src/persistence/validation.ts:89-159` (same blob in R2); rule stated at `docs/persistence/limits.md:61-84`; order at `operations.ts:139-178`.

**Cause.** The revision cache and the subject cache are size-checked separately, and a missed exact pin is added to the subject cache unchecked.

**Reproduction (17.12).** Cap 4, one stored source. One `records.create` with A, a derived artifact naming an absent parent, and C, a correction naming an absent target pin. Five slots are needed under the documented rule (2 proposed, 1 stored, 2 misses).

| Case at cap 4 | Order A, C | Order C, A |
|---|---|---|
| create, R3 and R2 | `invalid-record`, two dangling-reference | `limit-exceeded` (actual 5) |
| stale head, R3 | `conflict/stale-revision` | `limit-exceeded` |
| stale head, R2 | `conflict/stale-revision` | `conflict/stale-revision` |

With the pin pointing at a real stored artifact, both orders return one dangling-reference although five slots are needed. Confirmed by a second reviewer (mixed-missing-cap). No over-cap success; the materialised set stays within the cap; 84 attempts left all six tables unchanged on rejection. A fixed request always gets the same answer; only reordering changes it.

**Smallest fix.** One shared count (diff A.3, tested on 17.12): every five-slot case reports the limit at cap 4 in both orders; seven outcomes changed, all at cap 4; one control moved from `limit-exceeded` to the correct `wrong-kind`; caps 3 and 5 unchanged; no success became a failure or the reverse. Memory 88/0, PGlite 103/0, native conformance 42/0, operations 13/0, limits 27/0; the four new tests, run in both memory-store variants (eight runs), fail six times on unpatched code and pass eight times patched.

### F5 · Low · `workLimit` guidance is incomplete (docs)

`docs/persistence/limits.md:73-84`; `validation.ts:78-87,186-195`. (1) Validation needs collection plus at least one Job 2 step: a graph-free artifact fails at `workLimit=1` (actual 2) and passes at 2; a revision of a stored artifact fails at 3 and passes at 4 (17.12, both builds). (2) Exhaustion has two shapes: during collection, `invalid/limit-exceeded {limit:"workLimit",max,actual}`; inside Job 2, `invalid/invalid-record` with a `validation-budget-exceeded` issue, no numbers, possibly after other issues (17.12: `limit-exceeded` at 11–12, budget issue at 13–18, success at 19). A client reading only the code or the first issue misses the second shape. **Fix:** document the formula and both shapes and add the boundary tests; no code change.

### F6 · Low · the retry guide still promises `conflict` (docs, R3)

`docs/persistence/README.md:69-76`. Reproduction: fresh operation reference, an already stored revision or a stale head, `workLimit=1`: R2 returns `conflict/revision-exists` or `stale-revision`, R3 returns `invalid/limit-exceeded` (17.12 replay-after-reopen; PGlite replay-order). A client that refreshes its head only on `conflict` stops on `invalid`. **Fix:** qualify line 76 with the order given under area 4.

### F7 · Low · a failed receipt lookup replaces the write's SQLSTATE (inherited)

`src/persistence/operations.ts:182-206` (R2 `:165-189`). Reproduction (18.7, sqlstate-routing only): a deferred trigger raises 40001 at COMMIT four times, then a second session blocks the receipt read until its lock timeout. The caller sees only `unavailable` 55P03; with an unblocked read it sees 40001. No rows. **Fix:** keep the primary details and report the read-back code in a separate field.

### F8 · Low · two test gaps (present in R2 and R3)

(a) `test/postgres/concurrency.test.mjs:165-179` calls `inTransaction` with its own opening and retry count 1; `store.transact` (`postgres/index.ts:375-401`, default 3) is never driven to a retry by the live suite, so broken retry wiring in the store would pass (by inspection; no mutation run). **Fix:** add a `transact` case with a side-table conflict. (b) `test/support/persistence/validation-writes.mjs:62-76` asserts status and unchanged state, not `error.code` or issue paths. **Fix:** compare code and keyword arrays. The codes themselves were observed natively (area 3).

### F9 · Low · `status()` can reject (inherited, single source)

`src/persistence/operations.ts:280-294`: the `store.read` is not wrapped. `write()` is documented never to throw (`contracts.ts:590`); `status()` makes no such promise, but `OperationLookup` (`contracts.ts:324-328`) has no `unavailable` member, and the documented recovery path after a timeout is to call `status()`. Reproduction (16.15, search pg16-a): poll `status()` while another session runs `pg_terminate_backend` on its pool's backends; 0–1 rejections per seed. **Fix:** document the rejection or return a lookup variant.

### F10 · Low · multi-command `query` returns `rows: undefined` (inherited, hardening)

`src/persistence/pg-client.ts:22-36` (R2 `:22-28`); contract `contracts.ts:447-454`. Simulated driver result, server none (other-risks only); no store caller sends two commands. **Fix:** document one statement per call or reject array results.

## 6. Known limits (out of scope)

Medium-1 (a subject with 4096 revisions can no longer be revised or referenced at default limits), Low-4 (lineage writes scan the store under the writer lock), M2 (`pending` and `timeout` are not durable; the caller's timeout ends only its wait) and M3 (history records successful changes only). **Only M2 is worse than documented: see F1.** The 4,095/4,096/4,097 controls matched Medium-1 as documented; nothing was found worse for Low-4 or M3. The definitions come from the two flagged provenance items (section 2).

## 7. Owner evidence, not repeated

`TESSERA_STRICT_RUNTIME=1 npm run check` 1066/1066; `npm run test:postgres` 42/42 on 16.15, 17.12 and 18.7; `pg_terminate_backend` on a leased connection giving 57P01 and recovery. No item re-ran these as evidence. Patch items ran test files only to check their own diffs.

## 8. Open gaps

- F1 has no tested fix; `query_timeout` plus a server idle limit was not tested together; no stall probe on 17.12; lock-pool and finalize not run on 18.7.
- A cut during the WAL flush of COMMIT and a cut midway through a server-side ROLLBACK were never produced.
- Area 2: no search on 17.12; R2 not searched; no 40001 in either search; search checks 1, 2, 3, 5, 6 unproven by the negative control.
- Areas 3 and 4 ran on 17.12 only (plus PGlite).
- The three diffs were each tested alone, on 17.12, never combined. They touch different files.
- Reviewer independence and three items' cited sources are unverified as stated in section 2.

## Appendix A: proposed fixes (not applied; no commit was made)

Each diff is against `cd1c0915fc4705379761d9e5e1984fb41fa32830` and was applied only in a reviewer's disposable copy.

### A.1 F2: a distinct callback throw wins over a retryable session failure (from r3-veto-patch/retry-order; tested on 17.12)

```diff
diff --git a/src/persistence/postgres/sql.ts b/src/persistence/postgres/sql.ts
index c204350..7180ce3 100644
--- a/src/persistence/postgres/sql.ts
+++ b/src/persistence/postgres/sql.ts
@@ -114,6 +114,8 @@ export async function inTransaction<T>(
     } catch (error) {
       const failure = run.session?.failure ?? (run.thrown === undefined ? translate(error) : undefined);
       if (failure?.retryable) {
+        // A callback that replaces the session error has explicitly aborted the operation.
+        if (run.thrown !== undefined && run.thrown.error !== failure.error) throw run.thrown.error;
         if (attempt < retries) continue;
         throw new PersistenceError("unavailable", "the transaction kept failing to serialize", failure.error.details);
       }
diff --git a/test/persistence-postgres.test.mjs b/test/persistence-postgres.test.mjs
index 9a65368..b429f35 100644
--- a/test/persistence-postgres.test.mjs
+++ b/test/persistence-postgres.test.mjs
@@ -268,6 +268,68 @@ test("postgres store: a serialization failure is retried from the start, also at
   }
 });
 
+test("postgres store: a distinct callback throw overrides a retryable statement failure", async (t) => {
+  const client = await database(t);
+  for (const code of ["40P01", "40001"]) {
+    for (const serializationRetries of [1, 0]) {
+      let fail = false, runs = 0;
+      const store = await openPostgresStore({ client: intercept(client, { before: (sql) => {
+        if (fail && sql.includes("INTO tessera_operations")) {
+          fail = false;
+          throw sqlError(code);
+        }
+      } }), serializationRetries });
+      const before = await store.read(dump);
+      for (const veto of [new Error("veto"), undefined]) {
+        fail = true;
+        runs = 0;
+        await assert.rejects(store.transact(async (tx) => {
+          runs++;
+          try {
+            await writeOne(tx);
+          } catch (error) {
+            assert.deepEqual(error.details, { sqlstate: code });
+            throw veto;
+          }
+        }), (error) => error === veto);
+        assert.equal(runs, 1);
+        assert.deepEqual(await store.read(dump), before);
+      }
+    }
+  }
+});
+
+test("postgres store: rethrowing or swallowing a retryable failure still requires a successful transaction", async (t) => {
+  const client = await database(t);
+  for (const swallow of [false, true]) {
+    for (const serializationRetries of [1, 0]) {
+      let runs = 0;
+      const store = await openPostgresStore({ client: intercept(client, { before: (sql) => {
+        if (runs === 1 && sql.includes("INTO tessera_operations")) throw sqlError("40P01");
+      } }), serializationRetries });
+      const before = await store.read(dump);
+      const work = store.transact(async (tx) => {
+        runs++;
+        try {
+          await writeOne(tx);
+        } catch (error) {
+          if (!swallow) throw error;
+          return "ignored";
+        }
+        return "ok";
+      });
+      if (serializationRetries) {
+        assert.equal(await work, "ok");
+        assert.equal((await store.read(dump)).counts.operations, before.counts.operations + 1);
+      } else {
+        await assert.rejects(work, failsWith("unavailable", /serialize/));
+        assert.deepEqual(await store.read(dump), before);
+      }
+      assert.equal(runs, serializationRetries + 1);
+    }
+  }
+});
+
 test("postgres store: a backend failure is unavailable, is not retried, and carries no record content", async (t) => {
   const client = await database(t);
   let code = null;
```

### A.2 F3: do not send COMMIT on a lease already known lost (from r3-commit-loss-patch/saved-code; tested on 17.12)

```diff
diff --git a/src/persistence/pg-client.ts b/src/persistence/pg-client.ts
index a63bd1d..295f25e 100644
--- a/src/persistence/pg-client.ts
+++ b/src/persistence/pg-client.ts
@@ -64,6 +64,7 @@ export function createPgSqlClient(connectionString: string): SqlClient & { close
           if (!active) throw new Error("the SQL transaction has ended");
         }, () => lost));
         active = false;
+        if (lost !== undefined) throw lost;
         await connection.query("COMMIT");
         return result;
       } catch (error) {
diff --git a/test/pg-client.test.mjs b/test/pg-client.test.mjs
index 4ef7308..e5100d0 100644
--- a/test/pg-client.test.mjs
+++ b/test/pg-client.test.mjs
@@ -218,6 +218,46 @@ test("pg client: an error on a leased connection is handled and the connection i
   assert.equal(connections[1].listenerCount("error"), 0);
 });
 
+for (const code of ["57P01", "25P03"]) {
+  test(`pg client: saved ${code} prevents COMMIT after the callback resolves`, async (t) => {
+    const lost = sqlError(code);
+    const { client, calls, connections } = transport(t, {
+      statement: async (sql) => {
+        if (sql !== "BEGIN") throw new Error("not queryable");
+      },
+    });
+    await assert.rejects(client.transaction(async () => {
+      connections[0].emit("error", lost);
+      connections[0].emit("error", new Error("connection ended"));
+    }), (error) => error === lost);
+    assert.deepEqual(statements(calls), [[0, "BEGIN", undefined], [0, "ROLLBACK", undefined], [0, "release", true]]);
+    assert.equal(connections[0].listenerCount("error"), 0);
+  });
+}
+
+for (const stage of ["callback", "coded COMMIT", "uncoded COMMIT"]) {
+  test(`pg client: lease loss cannot replace a ${stage} rejection`, async (t) => {
+    const primary = stage === "coded COMMIT" ? sqlError("23514") : new Error(stage);
+    const { client, connections, calls } = transport(t, {
+      statement: async (sql) => {
+        if (sql === "COMMIT") {
+          connections[0].emit("error", sqlError("57P01"));
+          throw primary;
+        }
+        if (sql === "ROLLBACK") throw new Error("cleanup failed");
+      },
+    });
+    await assert.rejects(client.transaction(async () => {
+      if (stage === "callback") {
+        connections[0].emit("error", sqlError("57P01"));
+        throw primary;
+      }
+    }), (error) => error === primary);
+    assert.equal(connections[0].listenerCount("error"), 0);
+    assert.deepEqual(statements(calls).slice(-2), [[0, "ROLLBACK", undefined], [0, "release", true]]);
+  });
+}
+
 test("pg client: close ends the pool once, shares its pending result and rejects new work", async (t) => {
   const ended = Promise.withResolvers();
   const { client, calls } = transport(t, { end: () => ended.promise });
```

### A.3 F4: one shared validation count (from r3-cap-patch/shared-count; tested on 17.12)

```diff
diff --git a/src/persistence/validation.ts b/src/persistence/validation.ts
index b401e2e..cf69386 100644
--- a/src/persistence/validation.ts
+++ b/src/persistence/validation.ts
@@ -91,7 +91,10 @@ export async function validateWriteSet(reader: StoreReader, proposed: readonly C
   const records = [...proposed];
   const revisions = new Set(records.map(r => r.revisionId));
   const resolved = new Set(records.map(subjectIdOf));
-  function checkCount(count: number) {
+  // Both caches remember attempts. Charge only a new row or a final miss.
+  let count = records.length;
+  function charge() {
+    count++;
     if (count > limits.maxValidationRecords) {
       throw new PersistenceError("limit-exceeded", "Too many validation records",
         { limit: "maxValidationRecords", max: limits.maxValidationRecords, actual: count });
@@ -100,20 +103,23 @@ export async function validateWriteSet(reader: StoreReader, proposed: readonly C
   spend(records.length);
   async function include(id: RevisionId, exactPin = false): Promise<void> {
     if (revisions.has(id)) return;
-    checkCount(revisions.size + 1);
     spend(1);
     revisions.add(id);
     const row = await reader.revision(id);
     if (!row) {
       // A missing pin can still name an opaque artifact subject. Include it
       // so Job 2 can distinguish wrong-kind from dangling-reference.
-      if (exactPin && !resolved.has(id)) {
+      if (!exactPin) {
+        charge(); // Subject lookup already missed.
+      } else if (!resolved.has(id)) {
         resolved.add(id);
         const head = await reader.head(id);
         if (head) await include(head.revisionId);
+        else charge();
       }
       return;
     }
+    charge();
     checkRecordSize(row.record, limits);
     if (!validateCanonicalRecord(row.record).valid) {
       throw new PersistenceError("invalid-record", "Invalid referenced record");
@@ -149,11 +155,11 @@ export async function validateWriteSet(reader: StoreReader, proposed: readonly C
         if (pin) {
           await include(id as RevisionId, true);
         } else if (!resolved.has(id)) {
-          checkCount(resolved.size + 1);
           resolved.add(id);
           const head = await reader.head(id);
           if (head) await include(head.revisionId);
           else if (id.startsWith("urn:tessera:revision:")) await include(id as RevisionId);
+          else charge();
         }
       }
     }
diff --git a/test/support/persistence/validation-writes.mjs b/test/support/persistence/validation-writes.mjs
index 6fba1cd..e7f7cca 100644
--- a/test/support/persistence/validation-writes.mjs
+++ b/test/support/persistence/validation-writes.mjs
@@ -92,6 +92,46 @@ export function validationWrites(it, { dump, writeOne }) {
     });
   }
 
+  for (const stale of [false, true]) {
+    it(`validated writes share the subject and pin limit with a ${stale ? "stale" : "fresh"} head`, async store => {
+      await accept(store, "seed", stale ? [source, a] : [source]);
+      const child = artifact("a", 6, "missing");
+      const record = fixture("change/valid/correction");
+      const correction = { ...record, scope: "whole-record", sourceId: source.sourceId,
+        assertedAt: { ...record.assertedAt, sourceId: source.sourceId },
+        evidenceRevisionIds: [record.targetRevisionId] };
+      // Two proposals, one stored source, one absent parent and one repeated missing pin.
+      for (const records of [[child, correction], [correction, child]]) {
+        const { error } = await reject(store, records, { limits: { maxValidationRecords: 4 } });
+        assert.equal(error.code, "limit-exceeded");
+        assert.deepEqual(error.details, { limit: "maxValidationRecords", max: 4, actual: 5 });
+        const exact = await write(store, "attempt", records, { limits: { maxValidationRecords: 5 } });
+        assert.equal(exact.error.code, stale ? "stale-revision" : "invalid-record");
+      }
+    });
+  }
+
+  it("validated writes count a stored artifact reached by subject and pin once", async store => {
+    await accept(store, "seed", [source, a]);
+    const { evidenceRevisionIds, ...record } = fixture("change/valid/correction");
+    const correction = { ...record, scope: "whole-record", targetRevisionId: a.revisionId,
+      sourceId: source.sourceId, assertedAt: { ...record.assertedAt, sourceId: source.sourceId } };
+    await accept(store, "attempt", [correction, b], { limits: { maxValidationRecords: 4 } });
+  });
+
+  it("validated writes do not charge a missing pin that names an included subject", async store => {
+    const { evidenceRevisionIds, ...record } = fixture("change/valid/correction");
+    const correction = { ...record, scope: "whole-record", sourceId: source.sourceId,
+      assertedAt: { ...record.assertedAt, sourceId: source.sourceId } };
+    const id = correction.targetRevisionId;
+    await accept(store, "seed", [source, artifact(id, 6)]);
+    for (const records of [[artifact("b", 2, id), correction], [correction, artifact("b", 2, id)]]) {
+      const { error } = await reject(store, records, { limits: { maxValidationRecords: 4 } });
+      assert.equal(error.code, "invalid-record");
+      assert.deepEqual(error.details.issues.map(issue => issue.keyword), ["wrong-kind"]);
+    }
+  });
+
   it("validated writes reject a dangling reference beyond the first stored hop", async store => {
     await accept(store, "seed", [source]);
     // Legacy writes could leave a locally valid artifact with a missing parent.
```

## Appendix B: reproduction probes (copied from the items that ran them)

Both need Linux x64, a non-root user (`initdb` refuses root) and a disposable loopback-only cluster with trust authentication. Each item's result holds its complete commands and output.

### B.1 F1, silent lease (r3-stall-live-pg16/bounds; PostgreSQL 16.15; R3 and R2)

The probe pauses the driver's own socket right after the `LOCK TABLE` or `COMMIT` query is written, samples `pg_locks`, `pg_stat_activity` and the four table counts from a second session, then resumes. Setup, then the probe saved as `probe.mjs`:

```sh
git clone --quiet --no-checkout https://github.com/khaed1/Tessera.git repo
git -C repo log -1 --format='%H %T %P' origin/feature/job3-persistence
git -C repo log -1 --format='%H %T %P' origin/feature/job3-r2-reviewed
git -C repo diff --stat b3e7a69 cd1c091
for n in 2 3; do
  mkdir r$n
  git -C repo archive $( [ $n = 2 ] && echo b3e7a69 || echo cd1c091 ) | tar -xC r$n
  (cd r$n && npm ci --ignore-scripts --no-audit --no-fund && npm run build)
done
npm install --ignore-scripts --no-audit @embedded-postgres/linux-x64@16.15.0-beta.19
cat >setup.sh <<'SETUP'
set -e
D=$PWD/node_modules/@embedded-postgres/linux-x64/native
(cd "$D/lib"; ln -s libpq.so.5.16 libpq.so.5; for f in libicu*.60.2; do ln -s "$f" "${f%.2}"; done)
export LD_LIBRARY_PATH=$D/lib
"$D/bin/initdb" -D data -U postgres -A trust --no-locale -E UTF8 >init.log 2>init.err
SETUP
bash setup.sh
cat >run.sh <<'RUN'
set -e
D=$PWD/node_modules/@embedded-postgres/linux-x64/native
export LD_LIBRARY_PATH=$D/lib
"$D/bin/postgres" -D data -h 127.0.0.1 -p 37985 -c unix_socket_directories= >server.log 2>&1 &
pid=$!
trap 'kill -INT "$pid" || true; wait "$pid" || true' EXIT
sleep 1
node probe.mjs
RUN
bash run.sh
sed -e "s/\['r3','r2'\]/['r3']/" -e "s/build==='r3'?settings:/ /" -e 's/,timeoutMs:1750//' -e 's/sec()<2.5/sec()<31/' -e 's/sleep(20)/sleep(100)/' probe.mjs >default.mjs
sed 's/probe.mjs/default.mjs/' run.sh >default.sh
bash default.sh
```

```js
import {setTimeout as sleep} from 'node:timers/promises'
import assert from 'node:assert/strict'
import {createRequire} from 'node:module'
const url='postgres://postgres@127.0.0.1:37985/postgres'
const tables=['revisions','heads','operations','events'].map(t=>'tessera_'+t)
const now=()=>performance.now()
function sample(n, bad = false) {
  const end = String(n).padStart(12, "0");
  return { schemaVersion: "1", recordType: bad ? "bad" : "source",
    sourceId: `urn:tessera:source:00000001-0000-4000-8000-${end}`,
    revisionId: `urn:tessera:revision:00000004-0000-4000-8000-${end}`, sourceType: "unknown" };
}
function request(n, bad = false) { const r = sample(n, bad); return { operationRef: `silent-${n}`, type: "records.create", records: [r], expectedHeads: { [r.sourceId]: null } }; }
for(const build of ['r3','r2']){
 const pg=createRequire(new URL('./'+build+'/package.json',import.meta.url))('pg')
 const api=await import('./'+build+'/dist/persistence/index.js')
 const admin=new pg.Client(url)
 await admin.connect()
 const rows=async(sql,args)=>(await admin.query(sql,args)).rows
 console.log(await rows('show server_version'))
 const bootstrap=await api.openPostgresStore({client:api.createPgSqlClient(url),ownsClient:true})
 await bootstrap.close()
 const actor={id:'editor'},grant={id:'edit',actorId:'editor',recordTypes:'*',actions:['records.create','records.revise']}
 const authorizer=api.createAuthorizer([grant])
 const settings=['','connect_timeout=1','query_timeout=500','statement_timeout=700','lock_timeout=700','idle_in_transaction_session_timeout=900','keepalives=1&keepalives_idle=1']
 for(const setting of build==='r3'?settings:[''])for(const phase of ['LOCK TABLE','COMMIT']){
  await rows('TRUNCATE '+tables.join(','))
  const store=await api.openPostgresStore({client:api.createPgSqlClient(url+'?'+setting),ownsClient:true,migrate:false})
  const ops=api.createOperations({store,authorizer,timeoutMs:1750})
  const proto=pg.Pool.prototype, emit=proto.emit
  let c,t,thaw,release,config,answer
  const sec=()=>+((now()-t)/1000).toFixed(3)
  proto.emit=function(event,a,b,...rest){
   if(event==='acquire'&&!c){
    c=a
    const s=c.connection.stream, write=s.write
    const p=c.connectionParameters
    config=[c._connectionTimeoutMillis,p.query_timeout,p.statement_timeout,p.lock_timeout,p.idle_in_transaction_session_timeout,c.connection._keepAlive,c.connection._keepAliveInitialDelayMillis]
    s.write=function(buf,...args){
     const result=write.call(s,buf,...args)
     if(buf[0]===81 && buf.toString('utf8',5,buf.length-1)===(phase==='COMMIT'?phase:'LOCK TABLE tessera_lock IN EXCLUSIVE MODE')){
      t=now()
      s.pause()
      const queue=[]
      s.write=(...x)=>{queue.push(x);return true}
      thaw=()=>{s.write=write;for(const x of queue)write.apply(s,x);s.resume()}
     }
     return result
    }
   }
   if(event==='release'&&b===c)release=[sec(),!!a,this]
   return emit.call(this,event,a,b,...rest)
  }
  async function sampleDb(){
   const [r]=await rows(`select array[${tables.map(x=>'(select count(*)::int from '+x+')')}] as counts,
    (select state from pg_stat_activity where pid=$1) as state,
    (select count(*)::int from pg_locks where pid=$1 and relation='tessera_lock'::regclass
      and mode='ExclusiveLock' and granted) as locks`,[c?.processID??0])
   return [t?sec():null,r.counts.join(''),r.state,r.locks]
  }
  const before=await sampleDb()
  const start=now()
  const done=ops.write(actor,grant,request(123)).then(x=>answer=[+((now()-start)/1000).toFixed(3),sec(),x])
  for(let i=0;!t&&i<200&&!answer;i++)await sleep(5)
  if(!t)throw Error(JSON.stringify(answer))
  const during=await sampleDb()
  let prev=during,change
  while(sec()<2.5){
   await sleep(20)
   const next=await sampleDb()
   if(!change&&(prev[2]!==next[2]||prev[3]!==next[3]))change=[prev,next]
   prev=next
  }
  const frozen=release?.slice(0,2)??null, resume=sec()
  thaw()
  await done
  for(let i=0;!release&&i<200;i++)await sleep(5)
  assert(release)
  const idle=release[2].idleCount
  const after=await sampleDb()
  console.log(JSON.stringify({build,setting,phase,config,before,during,change,last:prev,answer,frozen,resume,release:release.slice(0,2),idle,after}))
  proto.emit=emit
  await store.close()
 }
 await admin.end()
}
```

### B.2 F2, callback veto after a real deadlock (r3-veto-patch/retry-order; PostgreSQL 17.12)

Setup: check out the frozen commit as `./repo`, `npm ci --offline --ignore-scripts`, compile with `tsc`, start a 17.12 server, export `TESSERA_PG_URL`, then `node probe.mjs before`. On frozen R3 the `distinct` rows print two calls and rows `[2,1,2,2,"r2"]` at retries 1; the assertions encode the frozen behaviour for `before` and the fixed behaviour for `after` (with diff A.1 applied and rebuilt).

```js
import assert from "node:assert/strict";
import { setTimeout as sleep } from "node:timers/promises";
import pg from "./repo/node_modules/pg/lib/index.js";
import { createPgSqlClient } from "./repo/dist/persistence/pg-client.js";
import { openPostgresStore } from "./repo/dist/persistence/postgres/index.js";
import { writeOne } from "./repo/test/support/persistence/conformance.mjs";
const phase = process.argv[2], base = process.env.TESSERA_PG_URL;
assert.ok(["before","after"].includes(phase));
const observer = new pg.Client({connectionString:base});
await observer.connect();
console.log(phase, (await observer.query("show server_version")).rows[0]);
async function run(kind, retries) {
  const schema = "probe_" + kind + "_" + retries + "_" + Date.now();
  await observer.query("create schema " + schema);
  function url(ms) {
    const u = new URL(base);
    u.searchParams.set("options", "-c search_path=" + schema +
      " -c statement_timeout=9000 -c deadlock_timeout=" + ms + "ms");
    return u.href;
  }
  const store = await openPostgresStore({client:createPgSqlClient(url(100)),
    ownsClient:true, serializationRetries:retries});
  const b = new pg.Client({connectionString:url(5000)});
  await b.connect();
  try {
    await store.transact(tx => writeOne(tx,{subjectId:"s",revisionId:"r1",operationRef:"seed"}));
    const veto = Error("veto"), pure = kind === "pure";
    let calls = 0, caught, thrown, result;
    if (!pure) {
      await b.query("begin");
      await b.query("select * from tessera_heads for update");
    }
    try {
      result = await store.transact(async tx => {
        calls++;
        let lock;
        if (!pure && calls === 1) {
          lock = b.query("lock table tessera_lock in exclusive mode");
          lock.catch(()=>{});
          const end = Date.now()+4000;
          while (!(await observer.query(
            "select 1 from pg_locks where pid=$1 and relation=$2::regclass and not granted",
            [b.processID,schema+".tessera_lock"])).rowCount) {
            assert.ok(Date.now()<end,"B did not queue");
            await sleep(10);
          }
        }
        try {
          await writeOne(tx,{subjectId:"s",revisionId:"r2",previousRevisionId:"r1",operationRef:"veto"});
        } catch (e) {
          caught = e;
          await lock;
          await b.query("rollback");
          if (kind === "swallow") return "ignored";
          throw kind === "distinct" ? veto : e;
        }
        if (pure) throw veto;
        return "ok";
      });
    } catch (e) { thrown = e; }
    const tables = ["revisions","heads","events","operations"];
    const fields = tables.map(t => "(select count(*)::int from "+schema+".tessera_"+t+")");
    fields.push("(select revision_id from "+schema+".tessera_heads)");
    const [state] = (await observer.query({text:"select "+fields.join(","),rowMode:"array"})).rows;
    console.log(kind,retries,calls,result,thrown===veto,thrown?.code,thrown?.details,caught?.details,state);
    if (pure) assert.equal(caught,undefined);
    else assert.deepEqual([caught.code,caught.details.sqlstate],["unavailable","40P01"]);
    const abort = pure || (kind==="distinct" && phase==="after");
    const success = !abort && retries===1;
    assert.equal(calls,success?2:1);
    assert.deepEqual(state,success?[2,1,2,2,"r2"]:[1,1,1,1,"r1"]);
    if (abort) assert.equal(thrown,veto);
    else if (success) assert.equal(result,"ok");
    else {
      assert.notEqual(thrown,caught);
      assert.deepEqual([thrown.code,thrown.details.sqlstate],["unavailable","40P01"]);
    }
  } finally {
    await b.end();
    await store.close();
    await observer.query("drop schema "+schema+" cascade");
  }
}
try {
  for (const n of [1,0]) for (const k of ["same","distinct","swallow"]) await run(k,n);
  await run("pure",1);
} finally { await observer.end(); }
```

## Appendix C: results this report rests on

Paths are `artifacts/goal/batches/<batch>/items/<item>/result.md` (`result.json` for the manifest) in this goal's files; the two root merges are `artifacts/goal/roots/1/01/result.md` and `.../02/result.md`. The hash is the first 16 hex digits of each file's SHA-256.

| Result | SHA-256 (first 16) |
|---|---|
| root merge 1-01 | `86652805e270efee` |
| root merge 1-02 | `1145d94785d4fee8` |
| r3-source-gate/manifest | `b8bdd91c2fb609e8` |
| r3-connection-review/lifecycle | `daa0a234645d0398` |
| r3-connection-review/commit-rollback | `c91d2831a35061f0` |
| r3-connection-review/sqlstate-routing | `fdee2e195be5a7c0` |
| r3-concurrency-review/test-coverage | `953ffeca14edc7fe` |
| r3-concurrency-review/atomicity | `984e728a3ec832e0` |
| r3-validation-review/resource-limits | `c7adb556a63b6734` |
| r3-compatibility-review/replay-order | `cc6b9998417f5cf7` |
| r3-compatibility-review/other-risks | `f79db6c5c2639a71` |
| r3-source-corroboration/provenance | `38594a6068a1d7f7` |
| r3-retry-adjudication/callback-veto | `b34f5dea005faca1` |
| r3-live-rejections/relations | `5380c3835e5897d3` |
| r3-live-rejections/cycles-budget | `1f078c1b9e0ffdb8` |
| r3-limit-adjudication/mixed-missing-cap | `2aa9a0bf40b6d5b3` |
| r3-native-upgrade/replay-after-reopen | `6a2c974f730d877a` |
| r3-stalled-connection/silent-stall | `a0031cb73e182721` |
| r3-joint-validity-race/cross-subject | `0b76b402df70eb14` |
| r3-veto-patch/retry-order | `4c4695a6423741a3` |
| r3-cap-patch/shared-count | `3ae82a01dd3d1094` |
| r3-commit-loss-patch/saved-code | `28352cdb44a68339` |
| r3-stall-live-pg16/lock-pool | `a1fc551c1ab39c1f` |
| r3-stall-live-pg16/finalize | `cfd6453f6e125cfb` |
| r3-stall-live-pg16/bounds | `7ec14be5903a22de` |
| r3-stall-live-pg18/lock-pool | `6e65f93a2722f9c8` |
| r3-stall-live-pg18/finalize | `bbe8a3f2353aa9d5` |
| r3-stall-live-pg18/bounds | `b23adf7c9f556baa` |
| r3-search-rerun/pg16-a | `053d2e4e0ae025c7` |
| r3-search-rerun/pg17-a | `c325adbdeb5473b4` |

Cited through the root merges only, not handed to the write-up directly: `r3-validation-review/stored-rejections` (PGlite), `r3-interleaving-search/pg16` and `/pg18` (did not run) through root merge 1-01; `r3-search-rerun/pg18-a` (18.7; SHA-256 `f42e4ab199605d14…`) and `/pg18-b` (did not run) through root merge 1-02.
