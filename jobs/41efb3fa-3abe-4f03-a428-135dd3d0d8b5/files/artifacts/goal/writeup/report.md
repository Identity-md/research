# Tessera Job 3 R2: validated writes, real PostgreSQL, review, package

## Outcome

**The goal is not fully met by the packaged files.** The packaged and independently reviewed commit, R2 (`b3e7a69`), has one open High finding against item 2 and two unmet requirements of item 1. A repaired commit, R3 (`cd1c091`), was built while writing this report. It mends them, but it is not attached as a package, no independent reviewer has read it, and its live suite has not run on a real server.

| | R2 `b3e7a696d0e1731d71d5875dcbfa68f1728f1133` | R3 `cd1c0915fc4705379761d9e5e1984fb41fa32830` |
|---|---|---|
| Delivered as | bundle, patch and SHA256SUMS on the goal's trunk (section 1) | the R2 bundle plus the diff in the appendix, with a recipe that gives this exact commit |
| Independent review | four reviewers who each say they wrote none of it (section 5) | **none**; I wrote the change and ran the checks in section 6 |
| `TESSERA_STRICT_RUNTIME=1 npm run check` | exit 0, 1045 passed, 0 failed, 0 skipped (run by ten separate items) | exit 0, 1066 passed, 0 failed, 0 skipped (my run only) |
| `npm run test:postgres` | 37 of 37 on PostgreSQL 17.7, 17.12 and 18.7 | **not run on a real server** (this machine cannot start one) |

| Item | R2 | R3 |
|---|---|---|
| 1. Validated writes (M4) | **Partly met.** Behaviour was right in every case reviewed. Two stated requirements are not met: three rejection kinds have no write-path test, and the limits are not applied before the stale-head check. Open: 4 Medium, 1 Low, and 1 Low shared with item 2. | Both gaps mended and tested offline. Medium-1, the lineage scan cost and Low-3 remain, now documented in `docs/persistence/limits.md`. |
| 2. Real PostgreSQL (M1) | **Not met for service use.** The client, vendoring, live suite and Azure job are present and pass, but H1 (High) is open: a backend that ends inside a transaction crashes the host process. Open: 1 High, 3 Low, and 1 Low shared with item 1. | H1 mended; shown through the real `pg` driver against a protocol stand-in, not against PostgreSQL. 2 Low remain. |
| 3. M2 and M3 documented | Met. No finding. | Unchanged. |

Findings on R2 as ranked in this report: 0 Critical, 1 High, 4 Medium, 5 Low (ten in all; their reviewers ranked them 1 High, 1 Medium, 8 Low). Section 5 lists each.

**Recommendation.** Do not put `createPgSqlClient` from R2 into a long-running service. Import the R2 bundle, rebuild R3 from the appendix (section 8), run `npm run test:postgres` on a real server and have R3 reviewed before use. If you want only reviewed code, import R2 and treat item 2 as not ready.

Nothing was pushed, opened or merged on `khaed1/Tessera`. No hosted CI ran: the Azure job has never been executed anywhere.

## 1. Commits and delivered files

Base, fetched for this report from `https://github.com/khaed1/Tessera`, branch `feature/job3-persistence`: commit `34bfc5c81cf56fcc99a0508f33a87253b84b21ee`, tree `f72df76a52d857f5c4e5e749765270dbeb1d3cb9`, sole parent `f330093cca937d8226359698998638a7eddebdf9`. That `main` is at that parent was checked in the goal's last episode and by `rc2-package/release`.

**R2, the packaged commit**

| | |
|---|---|
| Commit | `b3e7a696d0e1731d71d5875dcbfa68f1728f1133` |
| Tree | `1ff659ec00c25202d5255d904b6e12c9c1df4273` |
| Parent (one) | `34bfc5c81cf56fcc99a0508f33a87253b84b21ee` |
| Message | `feat(persistence): validated writes, node-postgres client and current limits` (one line, no trailers) |

The delivered files are in the goal's trunk, `https://github.com/identity-md-launches/goal-3879-tessera-job-3.git` at commit `67ece2c8be7e61314e602cd36f7c2ed106df634f`, the commit its waves reached. The trunk's own commits are staging and are never the owner's commit.

| Path | Bytes | sha256 |
|---|---|---|
| `delivery/tessera-job3-r2.bundle` | 162676 | `daae1f2d27f88cce384bd5ae64c0e4554a4ed0f190ad0e3b0aee785a19069655` |
| `delivery/tessera-job3-r2.patch` | 273597 | `d92feeec5bf4f973d18ad2a5574e652ec9c999a2400ed51e9901e8e9e35d2e83` |
| `delivery/SHA256SUMS` | 177 | `9f841f7db2cf4a3e894363e413ddd5fa69aeef3be56859a71250ac29590c737b` |

Checked by me for this report: `sha256sum -c SHA256SUMS` prints OK for both files; `git bundle verify` passes with prerequisite `34bfc5c`; the one head is `refs/heads/tessera-job3-r2` = `b3e7a69`; that commit has tree `1ff659ec`, the one parent and the message above. `rc2-package/release` built the three files straight after freezing the ref and before its write-up; `rc2-attest/a` and `rc2-attest/b` found that the bundle fetched into a clean base checkout and the patch applied with `git am` both give tree `1ff659ec`. `delivery/spare/` holds a second copy (same bundle bytes; patch sha256 `9f9cf19ce6e5d727dab9a5c03e6804f6685d03f4254e84d9fef22392b3c80ce2`).

**R3, the repaired candidate**

| | |
|---|---|
| Commit | `cd1c0915fc4705379761d9e5e1984fb41fa32830` |
| Tree | `9ca1be6c7976308dd831571344dd28d816995e37` |
| Parent (one) | `34bfc5c81cf56fcc99a0508f33a87253b84b21ee` |
| Author and committer | `IdentityMD contributor <contributor@identitymd.invalid>`, `1798160400 +0000` (R2's) |
| Message | the same line as R2, no trailers |

R3 is R2's tree with the appendix diff applied, committed as one child of the base. It is not a child of R2. I froze `refs/heads/tessera-job3-r3` and at once built a bundle (165226 bytes), a `format-patch` (283816 bytes) and SHA256SUMS. In clean base checkouts the bundle fetched to commit `cd1c091` and `git am` of the patch gave tree `9ca1be6c`. **Those three files cannot leave this machine:** this step may deliver only this report, and the goal has no episodes left to run a packaging wave. So R3 is delivered as the appendix diff and the recipe in section 8, which I ran from this report's own text and which reproduces the commit ID above.

## 2. Changed files

`git diff --name-status 34bfc5c b3e7a69`: 35 files, 24 added and 11 modified, +1737 −65.

- Modified: `azure-pipelines.yml`, `docs/persistence/README.md`, `package.json`, `package-lock.json`, `src/persistence/contracts.ts`, `src/persistence/index.ts`, `src/persistence/operations.ts`, `test/persistence-operations.test.mjs`, `test/support/persistence/conformance.mjs`, `test/toolchain.test.mjs`, `vendor/npm/manifest.json`.
- Added: `scripts/test-postgres.mjs`, `src/persistence/pg-client.ts`, `src/persistence/validation.ts`, `test/pg-client.test.mjs`, `test/pg-vendor.test.mjs`, `test/postgres/concurrency.test.mjs`, `test/postgres/conformance.test.mjs`, `test/support/persistence/real-postgres.mjs`, `test/support/persistence/validation-writes.mjs`.
- Added under `vendor/npm/`, 15 archives: `pg-8.23.1`, `pg-cloudflare-1.4.1`, `pg-connection-string-2.14.1`, `pg-int8-1.0.1`, `pg-pool-3.14.0`, `pg-protocol-1.16.1`, `pg-types-2.2.0`, `pgpass-1.0.5`, `postgres-array-2.0.0`, `postgres-bytea-1.0.1`, `postgres-date-1.0.7`, `postgres-interval-1.2.0`, `split2-4.2.0`, `types-pg-8.23.1`, `xtend-4.0.2` (each `.tgz`).

Two base tests were edited under unchanged names: the mixed-type fixture in `test/persistence-operations.test.mjs` now stores the source its records reference (2 events become 3), and the dependency list in `test/toolchain.test.mjs` gains `pg` and `@types/pg`. `rc2-review/suite-ci-docs` ran the base versions of both files on R2: only these two tests fail, and both edits follow from the required behaviour.

Vendoring (`rc2-review/postgres`): all 25 archives match `manifest.json`, `package-lock.json` and the npm registry's `dist.integrity`; every lock entry resolves to `file:vendor/npm/...`; each pg package has a `purpose` line in the manifest; `pg-native` is not installed; a shipped test swaps an archive and expects `EINTEGRITY`.

R3 against R2: 6 files, +154 −11. Against the base: 36 files, +1884 −69; the one more file is `docs/persistence/limits.md`.

| File | Change in R3 |
|---|---|
| `src/persistence/pg-client.ts` | An `error` listener on the leased connection for the length of the lease; a connection that errored is destroyed at release; a statement that fails after the loss reports the server's error with its SQLSTATE |
| `src/persistence/operations.ts` | Validation runs before the conflict checks; limit and budget errors are returned at once, other validation issues after the conflict checks |
| `test/pg-client.test.mjs` | The mock connection is an `EventEmitter`; one new test emits `error` on a leased connection |
| `test/support/persistence/validation-writes.mjs` | Five new shared cases: `duplicate-id` in both directions, `consistency`, `predecessor-cycle`, limits and budget before a stale head |
| `docs/persistence/limits.md` | New section "Validated writes": what the record count includes, the lineage scan, `workLimit`, the order of checks |
| `docs/persistence/README.md` | Names `createPgSqlClient` and `npm run test:postgres`; corrects the sentence that said writes validate single records only |

## 3. `TESSERA_STRICT_RUNTIME=1 npm run check`

All runs used Node 24.21.0 and npm 11.19.0, the versions `package.json` pins.

| Commit | Run by | Exit | Tests | Passed | Failed | Skipped |
|---|---|---|---|---|---|---|
| Base `34bfc5c` | `rc2-replay/pg17`, `rc2-replay/pg18`, `rc2-review/postgres`, `rc2-review/suite-ci-docs` | 0 | 952 | 952 | 0 | 0 |
| R2 `b3e7a69` | `rc2-package/release`, `rc2-package/spare`, `rc2-replay/pg17`, `rc2-replay/pg18`, the four `rc2-review` items, `rc2-attest/a`, `rc2-attest/b` | 0 | 1045 | 1045 | 0 | 0 |
| R3 `cd1c091` | me, on this machine, once | 0 | 1066 | 1066 | 0 | 0 |

- R2's last line: `[check] OK: 1045 tests passed (1045 pass, 0 skipped, 0 todo) in 35 suite(s)`. `rc2-attest` ran it in checkouts made from the delivered bundle. Its first try on Node 24.22.0 failed only the two toolchain-pin tests.
- The 952 base tests are kept: `rc2-replay/pg17` and `rc2-replay/pg18` each compared the test names in the base's TAP file with R2's, duplicates counted: 0 missing or renamed, 93 added (72 validated-write cases, 20 pg client, 1 vendor).
- `npm run check` stays offline: `scripts/check.mjs` is identical to the base (`rc2-review/suite-ci-docs`), and `rc2-review/postgres` ran install and check with an empty npm cache and a dead proxy.
- R3's last line: `[check] OK: 1066 tests passed (1066 pass, 0 skipped, 0 todo) in 35 suite(s)`, 0 cancelled, 2 min 30 s. 1066 is 1045 plus 20 (the five new shared cases on each of the four offline store set-ups) plus 1 (pg client). I did not rerun the name comparison; R3's test diff removes two lines, both in the pg client mock, and renames no test. Nobody else has run it.

## 4. `npm run test:postgres`

**R2.** Every run exited 0 with 37 tests, 37 passed, 0 failed, 0 skipped: 33 conformance cases and the four multi-connection tests.

| Run by | Server, from `SELECT version()` unless said | Runs |
|---|---|---|
| `rc2-replay/pg17` | `PostgreSQL 17.12 on x86_64-pc-linux-gnu, compiled by gcc (Ubuntu 7.5.0-3ubuntu1~18.04) 7.5.0, 64-bit` | 3 |
| `rc2-replay/pg18` | `PostgreSQL 18.7 on x86_64-pc-linux-gnu, compiled by gcc (Ubuntu 7.5.0-3ubuntu1~18.04) 7.5.0, 64-bit` | 3 |
| `rc2-review/postgres` | the same 18.7 string | 1 |
| `rc2-review/lineage` | `postgres --version`: `postgres (PostgreSQL) 18.7` | 1 |
| `rc2-review/suite-ci-docs` | 18.7, and 17.7 with a SCRAM password and the Azure job's user and database | 1 each |

- **The 17.7 row has no version string in the handed result, and that result names no package for the 17.7 server.** It is the version the Azure job pins (`postgres:17.7`). The reviewer who reopened this report states that they reran it on R2: a server from `@embedded-postgres/linux-x64` 17.7.0-beta.16, `select version()` = `PostgreSQL 17.7 on x86_64-pc-linux-gnu, compiled by gcc (Ubuntu 7.5.0-3ubuntu1~18.04) 7.5.0, 64-bit`, 37 of 37. That statement is theirs and is not among the results I was handed; I could not rerun it.
- Where the servers came from: each was a throwaway local server, started and stopped in one shell command. The 17.12 and 18.7 servers were stock binaries from npm `embedded-postgres` 17.12.0-beta.19 and 18.7.0-beta.19, with trust authentication on loopback TCP. For 17.7 see the bullet above.
- The four multi-connection tests, named in each `rc2-replay` run: two connections racing on one head publish one revision and one history event; a reader completes beside an open writer and keeps its snapshot; a lock waiter seen in `pg_locks` proceeds after the holder rolls back; a server SQLSTATE `40001` rolls back and the production retry loop succeeds. The 17.12 server log had one `could not serialize access` line per run. The runs left no schemas, tables or sessions.
- `rc2-review/suite-ci-docs` broke the code six ways (no writer lock, weak head check, readers at READ COMMITTED, readers taking the writer lock, no retry, COMMIT for ROLLBACK): each made a multi-connection test fail.
- Without `TESSERA_PG_URL`: exit 1, `[test:postgres] TESSERA_PG_URL is required: set it to a PostgreSQL test database URL (role must be able to CREATE SCHEMA).`
- `rc2-attest/a` and `rc2-attest/b` could not run the live suite: their machines ran only as root, and PostgreSQL refuses to start as root.

**R3: not run on a real server.** This machine also runs only as uid 0: `initdb` refuses root, a user namespace is refused (`unshare: Operation not permitted`) and there is no compiler. I did not work around PostgreSQL's root check. What I can report for R3:

- Without `TESSERA_PG_URL` it exits 1 with the message above (ran).
- With a server it should report 42 tests, the 37 plus the five new shared cases. That is a count from the code, not an observation.
- The reviewer who reopened this report states that R2 with the listener and discard change alone passed 37 of 37 on PostgreSQL 18.7 and that both crash probes then exited 0. R3 has that change, plus the SQLSTATE carry-over and the reordered write path, which no real server has run.

## 5. Review findings

**Who reviewed.** Four items of batch `rc2-review` (`lineage`, `limits`, `postgres`, `suite-ci-docs`) each rebuilt commit `b3e7a69` with tree `1ff659ec` and each opens with a sentence that its author wrote no part of R2, its components, their integration or the remedy diffs. The plane chose the seats; I report what each said and claim no more. The review that reopened this report is a fifth, later reading of R2. **No independent review of R3 exists.**

Verdicts on R2: `lineage` met (item 1, stored references and lineage); `limits` partly met (item 1, limits and effects); `postgres` partly met (item 2, client and vendoring); `suite-ci-docs` met (items 2 and 3: script, pipeline, docs).

Ranks: "reviewer" is the rank its reviewer gave. "Here" is the rank this report uses, raised where the reopening review showed the goal states the point as a requirement or measured a cost.

| ID | Review | Item | Reviewer | Here | Finding | R2 | R3 |
|---|---|---|---|---|---|---|---|
| H1 | postgres | 2 | High | High | A backend that ends while a transaction holds the connection crashes the process | open | mended, not reviewed |
| Medium-1 | limits | 1 | Medium | Medium | At default limits a subject with 4096 revisions cannot be revised or referenced | open | open, documented |
| Low-1 | limits | 1 | Low | Medium | `duplicate-id`, `consistency` and `predecessor-cycle` have no write-path test | open | mended, not reviewed |
| Low-2 | limits | 1 | Low | Medium | A stale head is reported before a limit or the work budget | open | mended, not reviewed |
| Low-4 | limits | 1 | Low | Medium | A lineage write reads every stored revision under the writer lock | open | open, documented |
| Low-3 | limits | 1 | Low | Low | An ID that resolves to nothing counts toward `maxValidationRecords` | open | open, documented |
| L1 | postgres | 2 | Low | Low | Idle-connection errors are dropped with no log or hook | open | open |
| L2 | postgres | 2 | Low | Low | That reviewer tested 18.7 only, the CI job pins 17.7 (a note) | answered by the 17.7 runs in section 4 | same |
| L1 | suite-ci-docs | 2 | Low | Low | `npm run test:postgres` hangs when the server accepts and never answers | open | open |
| L2 | suite-ci-docs | 1 and 2 | Low | Low | The README omits the driver and the live script; one sentence is out of date | open | mended, not reviewed |

Totals on R2: reviewer ranks 0 Critical, 1 High, 1 Medium, 8 Low; ranks here 0 Critical, 1 High, 4 Medium, 5 Low. By item, ranks here: item 1 has Medium-1, Low-1, Low-2, Low-4 and Low-3; item 2 has H1 and three Lows; the README finding belongs to both; item 3 has none.

### Critical

None.

### High

**H1. `src/persistence/pg-client.ts:34-63` in R2.** `pool.on("error")` covers idle connections only, and pg-pool removes its own listener when it hands a connection out. `transaction()` attaches none. When the server ends a leased connection (`idle_in_transaction_session_timeout`, `pg_terminate_backend`, restart, failover), `pg` emits `error` on the client and Node exits 1. Every read and write of the PostgreSQL store goes through this function, and writers wait in it for the table lock, so a routine server restart takes the embedding service down.

- `rc2-review/postgres`, on PostgreSQL 18.7: idle-timeout exits 1 with `Unhandled 'error' event`, `code: '25P03'`; `pg_terminate_backend` exits 1 with `code: '57P01'`; a kill during an active query rejects the query with `57P01` and still raises an uncaught `Connection terminated unexpectedly`. With a listener added to a copy of the built file, both exit 0 and six of six probes pass.
- The reopening review, on PostgreSQL 18.7 with the pinned runtime: the same two crashes, and a third through `openPostgresStore().transact`.
- Mine, on the pinned runtime: I built R2 from the delivered bundle and ran `createPgSqlClient` over loopback TCP against a stand-in that speaks the PostgreSQL wire protocol and sends `FATAL 57P01` before closing. It is not PostgreSQL, but the client code path is the real `pg` 8.23.1 driver. Idle in a transaction: exit 1, `throw er; // Unhandled 'error' event`, `code: '57P01'`. During an active query: exit 1, `Error: Connection terminated unexpectedly`, `Emitted 'error' event on Client instance`. I did not rerun the store-level probe, which needs a real server.

### Medium

**Medium-1. `src/persistence/validation.ts:150` and `:103`.** `previousRevisionId` is followed as a pin, so one reference to a subject loads its whole predecessor chain; Job 2 requires each predecessor in the set. `rc2-review/limits`, both adapters, default limits: revision 4096 of one subject succeeds; revision 4097, and a new artifact derived from that subject, return `invalid/limit-exceeded {"limit":"maxValidationRecords","max":4096,"actual":4097}`. Raising the limit restores writes. Cost before the limit, from the reopening review on PostgreSQL 18.7: one SELECT per earlier revision, about 0.28 ms each (8 ms at revision 2, 92 ms at revision 300), so about 1.2 s per write that cites a subject near 4096 revisions; that last figure is their projection. A code change would alter Job 2 semantics, which the goal excludes.

**Low-1, ranked Medium here.** The goal says to test each rejection kind. R2's shared cases assert `dangling-reference`, `wrong-kind`, `wrong-subject`, `ambiguous-model`, `derivation-cycle`, `lineage-cycle` and `validation-budget-exceeded`. No persistence test names `duplicate-id`, `consistency` or `predecessor-cycle`. `rc2-review/limits` removed the identifier-collision lookup and ignored the first two kinds: 83 of 83 tests still passed. The behaviour is right; the tests are missing.

**Low-2, ranked Medium here.** The goal says to apply `checkValidationRecords` and the work-step limit first. In R2's `apply()` the stale-head check runs before `validateWriteSet()`. My run on R2 (memory store): a revision with `workLimit: 1` and a stale head returns `conflict stale-revision`; with the current head it returns `invalid limit-exceeded {"limit":"workLimit","max":1,"actual":2}`. `rc2-review/limits` showed the same for the count limit. Nothing is written either way. The goal's sentence can also be read as "before `validateRecordSet`", which R2 does; both reviewers read it as "before any other verdict", and R3 follows them.

**Low-4, ranked Medium here.** `lineageIndex()` in `validation.ts` calls `reader.counts()` and then `reader.listRevisions(after, 64)` over every stored revision, full records included, whenever the validation set holds a lineage assertion that is neither disputed nor superseded. That is every create or revise of an ordinary lineage assertion, and any write whose references reach one. On PostgreSQL it runs inside the transaction that holds the database-wide writer lock, so other writers wait.

| Stored revisions | Lineage write | Plain artifact write | Source |
|---|---|---|---|
| 41 | 17 ms | 9 ms | reopening review, PostgreSQL 18.7 |
| 5,043 | 77 and 60 ms | 8 ms | same |
| 20,046 | 206 and 211 ms | 6 ms | same |
| 100,046 | 1082 and 1067 ms | 11 ms | same |
| 20,004 | 64 ms memory, 596 ms PGlite | 7 ms, 24 ms | `rc2-review/limits`, single runs |
| 5,044 | 17 and 16 ms | 2 ms | mine, memory store |
| 20,047 | 51 and 36 ms | 6 ms | mine, memory store |
| 100,050 | 209 and 223 ms | 44 ms | mine, memory store |

The PostgreSQL figures are the reopening reviewer's and I could not rerun them; mine confirm the linear growth on the memory store only. Theirs come to about 10.7 ms per 1,000 stored revisions with records near 400 bytes. Their straight-line projection: about 11 s per lineage write at 1,000,000 revisions, and the default 30 s write timeout near 2.8 million. That is well before the point where the default `workLimit` of 10,000,000 rejects such writes, which no one tested. The port has no reverse index from endpoint to assertion; adding one is a refactor the goal excludes. This is a current limit of item 1 on a large store.

### Low

- **Low-3** (`validation.ts:103`, `:152`). With a set of two records and `maxValidationRecords` 2, a missing parent gives `limit-exceeded` with `actual: 3`, not `dangling-reference`. Still `invalid`, nothing written. Kept by choice since RC1.
- **L1, postgres** (`pg-client.ts:20`). Read from code, no reproduction. Smallest fix: an optional `onError` callback.
- **L2, postgres.** A note about coverage, not a defect.
- **L1, suite-ci-docs** (`real-postgres.mjs:27`, `scripts/test-postgres.mjs:33`). `pg` 8.23.1 ignores the URL's `connect_timeout`; against a listener that accepts and stays silent the script was still waiting after 100 s. An unreachable server fails in 2 s, and the Azure job has `timeoutInMinutes: 20`. Smallest fix: a `timeout` on the `spawnSync` call.
- **L2, suite-ci-docs** (`docs/persistence/README.md:99-101`, `:135-137`).

### Earlier candidate

RC1 (`849952b`) was not released. Its review found High VAL-1 (a change pinned to stored lineage skipped graph expansion, so a stored cycle was accepted and written) and Medium VAL-2 and M-1 (a historical pin revived superseded edges and rejected valid writes). R2 is RC1 plus one change to `validation.ts` and three shared tests. `rc2-review/lineage` reran all three on memory and PostgreSQL 18.7 and found none still holds. It also compared 648 old-pin cases with Job 2 (612 valid, 36 cycles, all matched) and raced two PostgreSQL writers creating opposite edges: one committed, the other got `invalid` with `lineage-cycle`.

## 6. R3: what changed and how I checked it

I wrote R3 during this write-up, after reproducing the findings. Every check below is mine, on this machine, with Node 24.21.0 and npm 11.19.0.

**H1.** The listener and the discard at release are the fix `rc2-review/postgres` tried. I added the SQLSTATE carry-over: a statement that fails without a code after the connection was lost throws the server's own error. BEGIN, COMMIT and errors that carry a code are untouched.

- Against the stand-in, R3 build: idle case and active-query case both print `transaction rejected: terminating connection due to administrator command | code 57P01`, then `next transaction: {"rows":[]} | connections accepted 2`, `clean exit`, exit 0.
- New shipped test `pg client: an error on a leased connection is handled and the connection is destroyed`: it emits `error` on the leased mock connection, expects the rejection to be that error with `57P01`, `release(true)`, no listener left, and a working next transaction. Without the listener it fails; without the carry-over it fails.
- Not shipped: a test with the real driver. The offline guard refuses TCP in test processes, and this sandbox refuses to bind a Unix socket (`EPERM`), so I could not run one inside `npm run check`. No live test ends a backend, because I could not run one.

**Limits first.** Order of verdicts for a new operation in R3: (1) a limit or the work budget, `invalid`; (2) a reused revision or a stale head, `conflict`; (3) any other validation issue, `invalid`; (4) write. In R2, (2) came before (1) and (3).

- Same probe as in Low-2: stale head with `workLimit: 1` now returns `invalid limit-exceeded {"limit":"workLimit","max":1,"actual":2}`; stale head at default limits still returns `conflict stale-revision`; counts unchanged.
- New shared case `validated writes apply the limits and the budget before a stale head`, also for `maxValidationRecords`, and it checks that a stale head still wins over a dangling reference. Deferring limit errors behind the conflict check makes it fail.
- Cost of this order: a stale write now pays for validation before it is told `conflict`, lineage scan included.

**Rejection kinds.** Four new shared cases: an artifact ID equal to a stored revision ID; a revision ID equal to a stored artifact ID; a change whose scope pointer is absent from its stored target (`consistency`); a revision that closes a predecessor cycle with a stored row. The last needs a row written below the service, as a legacy write could leave it; the normal path cannot produce one. Each asserts the keyword and unchanged rows and history. Removing the identifier-collision lookup fails both `duplicate-id` cases on both memory set-ups; ignoring `consistency` and `predecessor-cycle` fails those two.

**Runs.** `node --test test/persistence*.test.mjs`: 247 passed, 0 failed (the reopening review counted 227 on R2). The strict check is in section 3. `git diff --quiet 34bfc5c cd1c091 -- src/contracts schemas` exits 0: Job 2's code and schemas are untouched.

**Not done for R3.** No review by anyone who did not write it. No run on a real PostgreSQL server: the live suite, the four multi-connection tests with the new order, and the crash probes against a real backend. No attached bundle, patch or SHA256SUMS. If any of that matters more than the fixes, R2 is the reviewed commit.

## 7. Limits

- **M2, documented and not implemented** (`docs/persistence/README.md:78-88` in R2): `pending` lives in one process's memory. Another instance reports `unknown`, and a write that timed out for the caller can still commit. `rc2-review/suite-ci-docs` saw each on PostgreSQL 18.7.
- **M3, documented and not implemented** (`README.md:55-65`): history holds successes only. Denied, invalid and conflicting attempts and replays add no event; the same review saw each. The database has the six existing tables and no attempt table.
- **Hosted CI.** The Azure job is opt-in (`runPostgres: true`, service image `postgres:17.7`). It was checked by reading, by Microsoft's published schema and by running its steps by hand with a stub for `docker`. It has never run on Azure.
- **Item 1 on large data.** Medium-1 and Low-4 above. One artifact needs `workLimit` 2 where Job 2 alone accepts 1, since collection also spends steps.
- **The serialization test** opens its own SERIALIZABLE transaction through the production retry loop. Ordinary writers use READ COMMITTED behind a table lock, so it proves the loop against a real `40001`, not that a normal write produces one.
- **Not tested by anyone:** TLS, `pgpass`, a remote server, PostgreSQL versions other than 17.7, 17.12 and 18.7, pool exhaustion and nested `transaction()` calls, a store near 10,000,000 revisions, an import on a live server.
- **Evidence.** The 17.7 version string and the PostgreSQL latency figures come from the reopening review, not from the handed results. `remedy/b` (a modified PostgreSQL 16.11 build, source-flagged) was not used. RC1's figures (strict 1033, live 34) belong to another commit and are not used above.

## 8. How to import

R2, the reviewed commit, from the trunk at `67ece2c`:

```bash
cd delivery && sha256sum -c SHA256SUMS
git -C <tessera> fetch <path>/delivery/tessera-job3-r2.bundle refs/heads/tessera-job3-r2
git -C <tessera> log -1 --format='%H %T %P' FETCH_HEAD   # b3e7a69... 1ff659e... 34bfc5c...
```

R3, in the same repository. Save the appendix block, without its fence lines and ending in one newline, as `r3.diff`; its sha256 is `0006419fc4cf549b64ccc179d432794a0d3db29441a13efc16c58965a26a32f2`.

```bash
git checkout -q b3e7a696d0e1731d71d5875dcbfa68f1728f1133
git apply --index r3.diff
git write-tree                      # 9ca1be6c7976308dd831571344dd28d816995e37
export GIT_AUTHOR_NAME='IdentityMD contributor' GIT_COMMITTER_NAME='IdentityMD contributor'
export GIT_AUTHOR_EMAIL=contributor@identitymd.invalid GIT_COMMITTER_EMAIL=contributor@identitymd.invalid
export GIT_AUTHOR_DATE='1798160400 +0000' GIT_COMMITTER_DATE='1798160400 +0000'
git commit-tree 9ca1be6c7976308dd831571344dd28d816995e37 -p 34bfc5c81cf56fcc99a0508f33a87253b84b21ee \
  -m 'feat(persistence): validated writes, node-postgres client and current limits'
# cd1c0915fc4705379761d9e5e1984fb41fa32830
```

With another identity or date the commit ID differs and the tree is the same. Then `npm run install:offline`, `TESSERA_STRICT_RUNTIME=1 npm run check` (expect 1066) and `TESSERA_PG_URL=... npm run test:postgres` (expect 42).

## Appendix: R2 to R3 diff

`git diff -U1 b3e7a69 cd1c091`, 12986 bytes.

````diff
diff --git a/docs/persistence/README.md b/docs/persistence/README.md
index 7d59685..29ed221 100644
--- a/docs/persistence/README.md
+++ b/docs/persistence/README.md
@@ -100,3 +100,5 @@ Replace the memory store with `await openPostgresStore({ client, ownsClient: tru
 Supply a `SqlClient` whose transaction callback uses one connection and rolls
-back on throw. The offline tests use vendored PGlite, PostgreSQL compiled
+back on throw. `createPgSqlClient(connectionString)` is that client on
+node-postgres; `TESSERA_PG_URL=<url> npm run test:postgres` runs the store's
+suite against a real server. The offline tests use vendored PGlite, PostgreSQL compiled
 to WebAssembly. See `test/support/persistence/pglite.mjs` for the wrapper.
@@ -134,5 +136,6 @@ does not authenticate its origin.
 Use compatible [limits](limits.md) for writes, export and restore. Check raw
-input with `checkJsonText` before parsing. Services validate individual records
-and predecessor links. Use `checkValidationRecords` before invoking Job 2's
-separate record-set validator. Archives are materialized in memory, so bound
+input with `checkJsonText` before parsing. A write validates each record, then the
+record set together with the stored records it references (see
+[validated writes](limits.md#validated-writes)). Use `checkValidationRecords`
+before invoking Job 2's record-set validator yourself. Archives are materialized in memory, so bound
 total backup size at the host before loading files.
diff --git a/docs/persistence/limits.md b/docs/persistence/limits.md
index 89d435e..f45a3ac 100644
--- a/docs/persistence/limits.md
+++ b/docs/persistence/limits.md
@@ -59,2 +59,22 @@ billion items is rejected from its length alone.
 
+## Validated writes
+
+A write validates its records together with the stored records they reference, read
+in the same transaction. Two costs grow with stored data, not with the request:
+
+- `maxValidationRecords` counts every earlier revision of each subject the write
+  revises or references, because Job 2 needs each predecessor in the set. At the
+  default, a subject with 4096 revisions cannot be revised or referenced again until
+  the limit is raised.
+- A write holding a current, undisputed lineage assertion reads every stored revision
+  once, in pages of 64, to find the assertions that share an endpoint. Its time grows
+  linearly with the store, and on PostgreSQL other writers wait behind it.
+
+`createOperations({ workLimit })`, by default 10000000, bounds the steps of one
+validation: one for each proposed record, each reference followed, each stored record
+loaded and each revision scanned, then Job 2's own. The limits and this budget are
+applied before the stale-head check, so a request over either is `invalid` even when
+its heads are stale; any other validation issue is reported after that check. An
+identifier that resolves to nothing still counts toward `maxValidationRecords`.
+
 ## Errors
diff --git a/src/persistence/operations.ts b/src/persistence/operations.ts
index 2586472..5122309 100644
--- a/src/persistence/operations.ts
+++ b/src/persistence/operations.ts
@@ -127,2 +127,8 @@ async function replay(reader: StoreReader, entry: LedgerEntry, digest: string):
 
+function overBudget(error: PersistenceError): boolean {
+  const issues = error.details?.issues;
+  return Array.isArray(issues) && issues.some(entry => entry !== null && typeof entry === "object"
+    && !Array.isArray(entry) && entry.keyword === "validation-budget-exceeded");
+}
+
 async function apply(tx: StoreTransaction, request: WriteRequest,
@@ -135,2 +141,13 @@ async function apply(tx: StoreTransaction, request: WriteRequest,
 
+  // Limits and budgets come first: a request too large to validate is invalid
+  // even when its heads are stale. Any other validation issue waits behind the
+  // conflict checks, whose answer tells the caller to refresh and try again.
+  let issue: PersistenceError | undefined;
+  try {
+    await validateWriteSet(tx, records, limits, workLimit);
+  } catch (error) {
+    if (!(error instanceof PersistenceError) || error.code !== "invalid-record" || overBudget(error)) throw error;
+    issue = error;
+  }
+
   if ((await tx.existingRevisions(revisions.map(r => r.revisionId))).size) {
@@ -148,3 +165,3 @@ async function apply(tx: StoreTransaction, request: WriteRequest,
 
-  await validateWriteSet(tx, records, limits, workLimit);
+  if (issue) throw issue;
   const counts = await tx.counts();
diff --git a/src/persistence/pg-client.ts b/src/persistence/pg-client.ts
index 1e269fd..a63bd1d 100644
--- a/src/persistence/pg-client.ts
+++ b/src/persistence/pg-client.ts
@@ -21,3 +21,4 @@ export function createPgSqlClient(connectionString: string): SqlClient & { close
 
-  function queryable(connection: Pool | PoolClient, check: () => void): SqlQueryable {
+  function queryable(connection: Pool | PoolClient, check: () => void,
+    lost: () => unknown = () => undefined): SqlQueryable {
     return {
@@ -25,4 +26,13 @@ export function createPgSqlClient(connectionString: string): SqlClient & { close
         check();
-        const result = await connection.query(sql, params);
-        return { rows: result.rows as R[] };
+        try {
+          const result = await connection.query(sql, params);
+          return { rows: result.rows as R[] };
+        } catch (error) {
+          // Once the server has ended a leased connection, pg rejects each later
+          // statement with a message only. Report the server's own error instead,
+          // so the store still receives the SQLSTATE.
+          const cause = lost();
+          const coded = (error as { code?: unknown } | null | undefined)?.code !== undefined;
+          throw cause === undefined || coded ? error : cause;
+        }
       },
@@ -40,2 +50,12 @@ export function createPgSqlClient(connectionString: string): SqlClient & { close
       let discard = false;
+      let lost: unknown;
+      // pg-pool takes its own listener off a connection it hands out. With none
+      // here, a backend that ends during the lease (shutdown, termination, a
+      // session timeout) emits an unhandled 'error' and Node exits. The socket
+      // is dead, so the connection is destroyed at release, never reused.
+      const onError = (error: unknown): void => {
+        discard = true;
+        lost ??= error;
+      };
+      connection.on("error", onError);
       try {
@@ -44,3 +64,3 @@ export function createPgSqlClient(connectionString: string): SqlClient & { close
           if (!active) throw new Error("the SQL transaction has ended");
-        }));
+        }, () => lost));
         active = false;
@@ -60,2 +80,4 @@ export function createPgSqlClient(connectionString: string): SqlClient & { close
         active = false;
+        // The pool attaches its idle listener again inside release().
+        connection.removeListener("error", onError);
         connection.release(discard);
diff --git a/test/pg-client.test.mjs b/test/pg-client.test.mjs
index e4ad9e0..4ef7308 100644
--- a/test/pg-client.test.mjs
+++ b/test/pg-client.test.mjs
@@ -3,2 +3,3 @@
 import assert from "node:assert/strict";
+import { EventEmitter } from "node:events";
 import test from "node:test";
@@ -26,3 +27,3 @@ function transport(t, { statement = async () => ({ rows: [] }), connectError, en
     const id = connections.length;
-    const connection = {
+    const connection = Object.assign(new EventEmitter(), {
       async query(sql, params) {
@@ -32,3 +33,3 @@ function transport(t, { statement = async () => ({ rows: [] }), connectError, en
       release(discard) { calls.push([id, "release", discard]); },
-    };
+    });
     connections.push(connection);
@@ -192,2 +193,29 @@ test("pg client: idle pool errors are handled, subsequent operations remain usab
 
+test("pg client: an error on a leased connection is handled and the connection is destroyed", async (t) => {
+  const lost = sqlError("57P01");
+  let dead = false;
+  const { client, calls, connections } = transport(t, {
+    statement: async () => {
+      if (dead) throw new Error("Client has encountered a connection error and is not queryable");
+      return { rows: [] };
+    },
+  });
+  await assert.rejects(client.transaction(async (tx) => {
+    await tx.query("SELECT 1");
+    assert.equal(connections[0].listenerCount("error"), 1);
+    dead = true;
+    // Without a listener EventEmitter throws here, as Node does for the process.
+    assert.equal(connections[0].emit("error", lost), true);
+    connections[0].emit("error", new Error("Connection terminated unexpectedly"));
+    await tx.query("SELECT 2");
+  }), (error) => error === lost && error.code === "57P01");
+  assert.equal(connections[0].listenerCount("error"), 0);
+  assert.deepEqual(statements(calls).slice(-2), [[0, "ROLLBACK", undefined], [0, "release", true]]);
+  assert.equal(calls.filter(([, sql]) => sql === "release").length, 1);
+  dead = false;
+  assert.equal(await client.transaction(async () => 5), 5);
+  assert.deepEqual(statements(calls).at(-1), [1, "release", false]);
+  assert.equal(connections[1].listenerCount("error"), 0);
+});
+
 test("pg client: close ends the pool once, shares its pending result and rejects new work", async (t) => {
diff --git a/test/support/persistence/validation-writes.mjs b/test/support/persistence/validation-writes.mjs
index 4e134bd..6fba1cd 100644
--- a/test/support/persistence/validation-writes.mjs
+++ b/test/support/persistence/validation-writes.mjs
@@ -140,2 +140,39 @@ export function validationWrites(it, { dump, writeOne }) {
 
+  const opaque = base.revisionId.slice(0, -2) + "09";
+  for (const [direction, seed, record] of [
+    ["an artifact ID that is a stored revision ID", stored, artifact(a.revisionId, 6)],
+    ["a revision ID that is a stored artifact ID", [source, artifact(opaque, 6)], artifact("e", 9)],
+  ]) {
+    it(`validated writes reject ${direction}`, async store => {
+      await accept(store, "seed", seed);
+      keywords([...seed, record], ["duplicate-id"]);
+      const { error } = await reject(store, [record]);
+      assert.deepEqual(error.details.issues.map(issue => issue.keyword), ["duplicate-id"]);
+      await accept(store, "attempt", [artifact("e", 8)]);
+    });
+  }
+
+  it("validated writes reject a change whose scope is absent from its stored target", async store => {
+    const model = minimal("model");
+    const { evidenceRevisionIds, ...record } = fixture("change/valid/correction");
+    const correction = scope => ({ ...record, targetRevisionId: model.revisionId, scope, sourceId: source.sourceId,
+      assertedAt: { ...record.assertedAt, sourceId: source.sourceId } });
+    await accept(store, "seed", [source, model]);
+    keywords([source, model, correction(["/absent"])], ["consistency"]);
+    const { error } = await reject(store, [correction(["/absent"])]);
+    assert.deepEqual(error.details.issues.map(issue => issue.keyword), ["consistency"]);
+    await accept(store, "attempt", [correction(["/name"])]);
+  });
+
+  it("validated writes reject a revision closing a predecessor cycle with a stored row", async store => {
+    await accept(store, "seed", [source]);
+    const next = { ...artifact("p", 8), previousRevisionId: artifact("p", 7).revisionId };
+    // Legacy writes could leave a head whose predecessor did not exist yet.
+    const head = { ...artifact("p", 7), previousRevisionId: next.revisionId };
+    await store.transact(tx => writeOne(tx, { subjectId: "p", revisionId: head.revisionId, record: head }));
+    keywords([source, head, next], ["predecessor-cycle", "predecessor-cycle"]);
+    const { error } = await reject(store, [next]);
+    assert.deepEqual(error.details.issues.map(issue => issue.keyword), ["predecessor-cycle", "predecessor-cycle"]);
+  });
+
   const models = [1, 2, 3].map(n => ({ ...minimal("model"),
@@ -231,2 +268,18 @@ export function validationWrites(it, { dump, writeOne }) {
 
+  it("validated writes apply the limits and the budget before a stale head", async store => {
+    const revise = (n, parent) => ({ ...artifact("a", n, parent), previousRevisionId: a.revisionId });
+    await accept(store, "seed", stored);
+    await accept(store, "revise", [revise(6)]);
+    for (const [options, limit] of [[budget(1), key ?? "workLimit"],
+      [{ limits: { maxValidationRecords: 1 } }, "maxValidationRecords"]]) {
+      const { error } = await reject(store, [revise(7)], options);
+      assert.deepEqual([error.code, error.details.limit], ["limit-exceeded", limit]);
+    }
+    // Within them the stale head still wins, also over another validation issue.
+    for (const record of [revise(7), revise(7, "missing")]) {
+      const { status, error } = await write(store, "attempt", [record]);
+      assert.deepEqual([status, error.code], ["conflict", "stale-revision"]);
+    }
+  });
+
   it("validated writes accept 4096 records and reject 4097 without changing storage", async store => {
````
