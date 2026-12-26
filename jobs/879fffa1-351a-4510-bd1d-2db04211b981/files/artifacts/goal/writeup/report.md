# Tessera Job 4 R2 — targeted corrections

**Release held at `bc5dc87`.** PostgreSQL 16, 17 and 18 each passed 66/66 tests. The strict check exited **1** with 1,244/1,245 passing. Duplicate URL hosts and four invisible Unicode operators remain unresolved. The proposed repair batch `r2-e5-final` exceeded the task length limit and never ran.

## Frozen files

[Delivery directory](https://github.com/identity-md-launches/goal-3900-tessera-job-4/tree/b86baa7c2064bd9fee9e35e6c83879e8c9129bd9/delivery/job4-r2) · [Freeze manifest](https://raw.githubusercontent.com/identity-md-launches/goal-3900-tessera-job-4/b86baa7c2064bd9fee9e35e6c83879e8c9129bd9/delivery/job4-r2/manifest.json) · [Replay instructions](https://raw.githubusercontent.com/identity-md-launches/goal-3900-tessera-job-4/b86baa7c2064bd9fee9e35e6c83879e8c9129bd9/delivery/job4-r2/evidence/README.md)

The goal trunk [identity-md-launches/goal-3900-tessera-job-4](https://github.com/identity-md-launches/goal-3900-tessera-job-4.git) reached `b86baa7c2064bd9fee9e35e6c83879e8c9129bd9`. It holds the overlay, delivery files and reviews. To reconstruct [Tessera](https://github.com/khaed1/Tessera), start at pinned main, fetch the Job 4 bundle, then fetch the R2 bundle.

| Revision | Commit | Tree |
|---|---|---|
| R2 · `refs/heads/r2` | `bc5dc871cb204b8429c9f4207615dce0211bf322` | `d5ecc8dc0312a6e142c2ce193fd82aa4b52ca248` |
| Job 4 · sole parent of R2 | `4e5fe678f63626b99fc10d405aeb4aab93f8c8ca` | `447d2c2f4d21cdcaffdc95ce9b64928254f7ab3a` |
| [Pinned main](https://github.com/khaed1/Tessera/commit/6edf37569d49f2f3fce18c3f9250a36b40b52e55) · sole parent of Job 4 | `6edf37569d49f2f3fce18c3f9250a36b40b52e55` | `e75c05e7d82a05134905843a507532f90ca0eef7` |

The [Job 4 bundle](https://raw.githubusercontent.com/identity-md-launches/goal-3897-tessera-job-4/36ddf7f30d44074b930519ca0bc0c09b30b6cf2b/delivery/job4-final/tessera-job4.bundle) at `identity-md-launches/goal-3897-tessera-job-4@36ddf7f30d44074b930519ca0bc0c09b30b6cf2b` matched SHA-256 `c3c7cf5d5a3fea942ae6f725ecb3dffa7543cc08ce10fbf0101c6a1648912105`. The baseline [report](https://raw.githubusercontent.com/identity-md-launches/goal-3897-tessera-job-4/36ddf7f30d44074b930519ca0bc0c09b30b6cf2b/delivery/job4-final/report.md), [store review](https://raw.githubusercontent.com/identity-md-launches/goal-3897-tessera-job-4/36ddf7f30d44074b930519ca0bc0c09b30b6cf2b/delivery/job4-final/review-store.md) and [CLI review](https://raw.githubusercontent.com/identity-md-launches/goal-3897-tessera-job-4/36ddf7f30d44074b930519ca0bc0c09b30b6cf2b/delivery/job4-final/review-cli.md) were checked against that revision.

`r2-e3-integrate-freeze/integrate` froze one commit without attribution trailers, then built the three files together. I verified the checksums and ancestry. Fetching the bundle and independently applying the patch to Job 4 reproduced the same R2 tree.

| Download | SHA-256 |
|---|---|
| [tessera-job4-r2.bundle](https://raw.githubusercontent.com/identity-md-launches/goal-3900-tessera-job-4/b86baa7c2064bd9fee9e35e6c83879e8c9129bd9/delivery/job4-r2/tessera-job4-r2.bundle) | `e8d322f0c7a49843115ffdd7b7f39cef94d784f502eaef620ac2dd298331e3f1` |
| [tessera-job4-r2.patch](https://raw.githubusercontent.com/identity-md-launches/goal-3900-tessera-job-4/b86baa7c2064bd9fee9e35e6c83879e8c9129bd9/delivery/job4-r2/tessera-job4-r2.patch) | `e93973ab632a67bad792c118eb95626cd341d4b853edcff8bbe7739e08cf5e7e` |
| [SHA256SUMS](https://raw.githubusercontent.com/identity-md-launches/goal-3900-tessera-job-4/b86baa7c2064bd9fee9e35e6c83879e8c9129bd9/delivery/job4-r2/SHA256SUMS) | `ac8868f218a67ba72e6bdecf657a3f60acd996a253a54251d9325440aae785a5` |

## Independent review

Three independent reviewers covered all five points and declared no authorship. Their reviews supersede the pending status in the manifest. [Storage](https://raw.githubusercontent.com/identity-md-launches/goal-3900-tessera-job-4/b86baa7c2064bd9fee9e35e6c83879e8c9129bd9/delivery/job4-r2/review-storage.md) and [tests](https://raw.githubusercontent.com/identity-md-launches/goal-3900-tessera-job-4/b86baa7c2064bd9fee9e35e6c83879e8c9129bd9/delivery/job4-r2/review-tests.md) accepted all five code changes. The [CLI reviewer](https://raw.githubusercontent.com/identity-md-launches/goal-3900-tessera-job-4/b86baa7c2064bd9fee9e35e6c83879e8c9129bd9/delivery/job4-r2/review-cli.md) rated points 2 and 4 partial. I reproduced both exceptions on the unchanged build.

| Severity | Finding and disposition |
|---|---|
| Critical / High | None reported. |
| Medium · M-2 | At `src/cli/inspect.ts:65`, `postgres:///catalog?host=private.invalid&host=` passes validation on the first host. The driver takes the empty last value and defaults to `localhost:5432`. Intercepting the attempted connection gave exit 5 even with a conflicting `PGHOST`. Reject the ambiguous URL with exit 4 before connecting. |
| Medium · strict check | The tests reviewer rated the missing exit 0 Medium. Storage and CLI recorded it as informational. The full check remains open. |
| Low · L-7 | At `src/cli/inspect.ts:136–138`, U+2061–U+2064 remain literal in Arabic text. These invisible operators can make different names look identical. Extend the text escape set and Arabic regression to cover them. |
| Info | The [path probe](https://raw.githubusercontent.com/identity-md-launches/goal-3900-tessera-job-4/b86baa7c2064bd9fee9e35e6c83879e8c9129bd9/delivery/job4-r2/evidence/socket-paths.mjs) checks directory selection only. The tests reviewer completed focused checks but did not finish a full strict run. |

Review results come from `r2-e4-review/review-storage`, `r2-e4-review/review-tests` and `r2-e4-review/review-cli`.

## 1. M-1 — inbound discovery

Migration 3 rebuilds `tessera_inbound` on `(target_kind, target_key, (sequence + 0), ordinal)` under the writer lock. Budget time and space for the rebuild. The query seeks strictly after the cursor and orders by the same expression and ordinal. Adding zero preserves order while distinguishing it from the global primary key. Tests covered rollback and retry. Storage review confirmed continuation across migration with repeated references.

Each completed `npm run test:postgres` replay matched integration. The links give the server versions from `SHOW server_version`, SQL, bindings and plans. An earlier PostgreSQL 17 attempt failed to connect before server startup.

| Server | Replay | Exit | Passed | Skipped | Plans before / after |
|---|---|---:|---:|---:|---:|
| [16.9](https://raw.githubusercontent.com/identity-md-launches/goal-3900-tessera-job-4/b86baa7c2064bd9fee9e35e6c83879e8c9129bd9/delivery/job4-r2/evidence/pg16.json) | `r2-e4-pg/pg16` | 0 | 66/66 | 0 | 6 / 24 |
| [17.5](https://raw.githubusercontent.com/identity-md-launches/goal-3900-tessera-job-4/b86baa7c2064bd9fee9e35e6c83879e8c9129bd9/delivery/job4-r2/evidence/pg17.json) | `r2-e4-pg/pg17` | 0 | 66/66 | 0 | 6 / 24 |
| [18.1](https://raw.githubusercontent.com/identity-md-launches/goal-3900-tessera-job-4/b86baa7c2064bd9fee9e35e6c83879e8c9129bd9/delivery/job4-r2/evidence/pg18.json) | `r2-e4-pg/pg18` | 0 | 66/66 | 0 | 6 / 24 |

The tests wrote model revisions in batches of 250, clustering matches last. They replayed Job 4 SQL and its v2 index transactionally on the same rows, checked result equality and rolled back the index swap. Both versions used `EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON)` after ordinary `ANALYZE tessera_links`, without hints or statistics tuning.

**First / continuation** pairs agreed across servers. Examined rows count 25 results, one lookahead and any removals. Hits and reads count shared blocks at the scan node. PK denotes `tessera_links_pkey` and target denotes `tessera_inbound`.

| Records | Unrelated prefix | Version · index | Rows examined | Hits | Reads |
|---:|---:|---|---:|---:|---:|
| 5,000 | 2,500 | Job 4 · PK | 2,527 / 26 | 55 / 3 | 0 / 0 |
| 5,000 | 2,500 | R2 · target | 26 / 26 | 4 / 5 | 0 / 0 |
| 10,000 | 7,500 | Job 4 · target | 26 / 26 | 1 / 5 | 3 / 0 |
| 10,000 | 7,500 | R2 · target | 26 / 26 | 4 / 6 | 0 / 0 |
| 10,000 | 5,000 | Job 4 · PK | 5,027 / 26 | 108 / 4 | 0 / 0 |
| 10,000 | 5,000 | R2 · target | 26 / 26 | 4 / 6 | 0 / 0 |

Adding 5,000 unrelated records while holding 2,500 matches fixed left R2 at **26 rows per page**. Job 4 already used the target index at 25% matches. At 50% it filtered 2,501 and 5,001 links on page one, including an extra revision link. Continuations began inside the matching cluster.

All 72 R2 plans showed `Limit` over one target index scan with both equalities and the exclusive tuple in `Index Cond`, one loop and zero filter or recheck removals. Limits 1 and 100 examined 2 and 101 rows per page. Rare subject and revision lookups examined one each. Posting counts exclude B-tree traversal, dead tuples, hydration and projection. Buffers depend on cache state. Other distributions or versions may change plans.

## 2–4. Inspect

- **M-2 · environment.** Before pool creation, the CLI clears `PG*`, overrides the cached user and suppresses password-file fallback. Eight tests cover `TESSERA_PG_URL` with explicit and omitted fields, conflicting `PGHOST`, `PGPORT`, `PGUSER`, `PGDATABASE` and `PGPASSWORD`, malformed or empty ports and a silent peer. The tests showed no ambient fallback or exit 13. Checkout has a two-second timeout. The CLI reviewer measured 657 ms without overrides and 617 ms with malformed `PGPORT` on a responding peer, both exit 5. The duplicate-host finding concerns URL parsing.
- **M-3 · archive.** The CLI checks open handles and counts bytes before decoding against a shared 256 MiB budget for the manifest and three data files. One probe byte detects overflow. The [boundary probe](https://raw.githubusercontent.com/identity-md-launches/goal-3900-tessera-job-4/b86baa7c2064bd9fee9e35e6c83879e8c9129bd9/delivery/job4-r2/evidence/archive-boundary.mjs) decoded 268,435,456 bytes, rejected one more and returned 5 for post-check replacement. Tests covered growth, short reads, split UTF-8 and cleanup. Oversize and inaccessible paths return 5. Invalid content returns 4. Every archive call, including a miss or continuation, rereads, validates, replays and reindexes the entire export in memory. N pages cost N full replays. The limit provides neither a heap bound nor a snapshot.
- **L-7 · display.** Only text escapes U+061C, U+200B–U+200F (including U+200E and U+200F), U+2060 and U+FEFF. Stored Arabic names and JSON retained these characters. Exact search matched the marked name and missed after the marks were removed.

## 5. Socket fixture and strict check

The original test let a long `TMPDIR` push the Unix socket pathname past 107 bytes. An unhandled `listen()` error could then abort Node. R2 counts the whole UTF-8 path including the random suffix and socket filename, uses `TMPDIR` through 100 bytes and `/tmp` above that, and rejects listen errors. The path probe confirmed the 100/101 boundary. The driver and protocol assertions are unchanged.

**`TESSERA_STRICT_RUNTIME=1 npm run check`** ran with Node 24.21.0 and npm 11.19.0. All completed runs below exited 1 with one failure and zero skips.

| Run | Job 4 passed | R2 passed | R2 failure in `test/pg-client-socket.test.mjs:78` |
|---|---:|---:|---|
| Integration, storage review, CLI review (each) | — | 1,244/1,245 | `listen EPERM` |
| `r2-e4-strict/strict-a` | 1,229/1,230 | 1,244/1,245 | `listen EPERM` |
| `r2-e4-strict/strict-b` | 1,229/1,230 | 1,244/1,245 | `ENOENT` creating the fallback directory |
| `r2-e4-strict-mac/mac` | 1,229/1,230 | 1,244/1,245 | `listen EPERM` |
| Local rerun for this report | — | 1,244/1,245 | `listen EPERM` |

These setup failures are separate from the original length bug. In standalone protocol runs on the R2 build, `r2-e4-socket-guest/guest-a` (direct) and `r2-e4-socket-guest/guest-b` (Linux guest) each passed R2 with short, long and multibyte paths. Job 4’s unchanged test passed short and aborted with 121- and 125-byte `TMPDIR` values respectively. Isolated successes cannot establish a full strict pass.

Suite counts and the diff confirm **all 1,230 tests retained**. Job 4 reported the abort under the filename. R2 reported the same test by name. The 15 additions cover upgrade (1), environment (8), Arabic display (1) and archives (5). Three new live cases run separately.

## Files changed from Job 4

| Area | Paths |
|---|---|
| Documentation and runner | `docs/persistence/README.md`, `scripts/test-postgres.mjs` |
| CLI and archive | `src/cli/inspect.ts`, `src/persistence/export.ts` |
| PostgreSQL | `src/persistence/postgres/discovery.ts`, `src/persistence/postgres/migrations.ts` |
| Tests | `test/discovery-upgrade.test.mjs`, `test/inspect-env.test.mjs`, `test/inspect.test.mjs`, `test/persistence-archive.test.mjs`, `test/pg-client-socket.test.mjs`, `test/postgres/inbound.test.mjs` |

The 12-file diff (+432/−20) leaves canonical semantics, authorization, `verify`, `pg-client`, configuration and dependencies unchanged. All checks were local. Release requires both CLI corrections, a full strict run exiting 0, and fresh PostgreSQL tests and independent review on the replacement commit.
