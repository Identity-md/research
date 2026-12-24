# Tessera Job 3 — Persistence, Authorization, Operation History: delivery report

Date: 2026-12-24. Target repository: `https://github.com/khaed1/Tessera`, base `main` @ `f330093cca937d8226359698998638a7eddebdf9`.

## 1. Where this stands

**The implementation is complete and passes the strict check. The Git bundle, the patch and `SHA256SUMS` are not attached as files.** They are rebuilt, with the same commit and tree IDs, by one command from the goal's public repository (section 3).

Why the files are missing: the goal's last wave had fifteen targets. Ten landed (shared API, JCS, limits, authorization, memory store, PostgreSQL adapter, operations, archive, integration, release tool). The `repair` target's code and notes are on the trunk, but its re-check on a second machine was still open when the goal's five episodes ran out, so the four targets behind it (`final-review`, `patch`, `bundle`, `report`) never started. This write-up step may deliver one Markdown file only.

To close that gap as far as one file can, I (the goal's orchestrator; I wrote the briefs and none of the code) did the following on 2026-12-24 while writing this report:

- confirmed the base SHA with `git ls-remote`;
- built the release commit from the trunk with the goal's own `tools/release.mjs`, built the bundle and the patch, and verified both with the tool;
- cloned the bundle into an empty repository and ran `TESSERA_STRICT_RUNTIME=1 npm run check` on that restored tree: exit 0, 952 of 952 tests;
- read the persistence sources and reviewed them against items 1–7 (section 7), and probed the built API on on-disk PGlite and the memory store.

| Delivery item | State |
|---|---|
| One new commit whose parent is `f330093` | Built and verified; commit `a9f7b61ae6dff832af2798b4c3ec51c1b8ee4a00`. Reproducible from the trunk; not attached as a file. |
| Independent review of the final code against items 1–7 | Section 7. Done by the orchestrator, not by the separate reviewer that was planned. 0 blockers, 4 major findings, 9 minor. |
| Self-contained Git bundle, patch, `SHA256SUMS` | **Not attached.** Built and verified here; sizes, SHA-256 values and the rebuild command are in section 3. |
| Short report | This document. |
| No hosted CI claim; nothing pushed, opened or merged on `khaed1/Tessera` | Held. Every check result below is a local run. |

## 2. Identifiers

| | |
|---|---|
| Base (confirmed by `git ls-remote https://github.com/khaed1/Tessera.git refs/heads/main`) | `f330093cca937d8226359698998638a7eddebdf9` |
| Job 3 commit | `a9f7b61ae6dff832af2798b4c3ec51c1b8ee4a00` |
| Job 3 tree | `f72df76a52d857f5c4e5e749765270dbeb1d3cb9` |
| Parent of the Job 3 commit (sole) | `f330093cca937d8226359698998638a7eddebdf9` |
| Branch in the bundle | `tessera-job3` (also `HEAD`) |
| Goal repository (trunk) | `https://github.com/identity-md-launches/goal-3876-tessera-job-3.git` |
| Trunk commit the waves reached | `487862011e7cbdc8f2da5e44b64c9110f8873539` |

The trunk is an overlay, not a copy of Tessera: `overlay/<path>` is each new or changed file as it sits at `<path>` in Tessera. `PLAN.md`, `review/` and `tools/` exist only on the trunk and are not in the Job 3 commit.

The commit's author, committer, date and message are constants in `tools/release.mjs` (`IdentityMD contributor <contributor@identitymd.invalid>`, `2026-12-24T18:00:00+0000`, subject `feat: add persistence, authorization and operation history (Job 3)`; the message ends with a `Co-Authored-By` trailer the tool's author wrote). That is what makes the commit ID reproducible. Re-authoring on import changes the commit ID and leaves the tree ID as it is.

## 3. Bundle, patch and checksums: how to obtain them

```sh
git clone https://github.com/identity-md-launches/goal-3876-tessera-job-3.git job3 && cd job3
git checkout 487862011e7cbdc8f2da5e44b64c9110f8873539
node tools/release.mjs ids             # commit a9f7b61a…4a00, tree f72df76a…3cb9
node tools/release.mjs build bundle    # delivery/tessera-job3.bundle
node tools/release.mjs build patch     # delivery/tessera-job3.patch
node tools/release.mjs verify bundle && node tools/release.mjs verify patch
```

The tool needs Node.js, Git, and network access to `github.com` (the pinned base) and `registry.npmjs.org` (the PGlite tarball, which it checks against the SHA-512 in `vendor/npm/manifest.json` before committing it). It builds the commit in the Git index from the pinned base, `overlay/` and the checked tarball.

What I got from those commands with Git 2.43.0, all five exiting 0:

```text
748c728c87621c2f89741a0c541eeea176d1640c1d53c4fc748dce36fddfba4f  tessera-job3.bundle
4cff6e9a2d067a0ca91359ff0b6c838ea329bdaf4967caefdffea6c9e2e2fae8  tessera-job3.patch
```

| File | Bytes | What was verified |
|---|---|---|
| `tessera-job3.bundle` | 11,617,327 | `git bundle verify` in an empty repository, no prerequisites; refs are exactly `HEAD` and `refs/heads/tessera-job3` at `a9f7b61`; full history, not shallow; `git fsck --full` clean; checkout tree equals `f72df76`. A plain `git clone` of it checks out `tessera-job3`. |
| `tessera-job3.patch` | 7,359,440 | `git format-patch --binary --full-index`; `git am --keep-cr --committer-date-is-author-date` on `f330093` reproduces commit `a9f7b61` and tree `f72df76`. |

Pack bytes can differ between Git versions, so another Git may give a bundle with a different SHA-256. The commit and tree IDs are the stable check; `verify` compares those.

Importing, once the owner has the files:

```sh
git fetch /path/to/tessera-job3.bundle tessera-job3     # then inspect FETCH_HEAD
# or, on a checkout of f330093:
git am --keep-cr tessera-job3.patch                     # tree f72df76; add --committer-date-is-author-date and the
                                                        # committer identity above to get commit a9f7b61 as well
```

## 4. Changed files

`git diff --stat f330093 a9f7b61`: 29 files changed, 5,175 insertions, 1 deletion. Nothing is removed and nothing under `docs/architecture/` is touched.

Changes to existing files (4):

| File | Change |
|---|---|
| `package.json` | +1 line: devDependency `@electric-sql/pglite` → `file:vendor/npm/electric-sql-pglite-0.2.13.tgz` |
| `package-lock.json` | +8 lines: the same package, version 0.2.13, with its integrity |
| `vendor/npm/manifest.json` | +9 lines: origin, SHA-512 integrity, license of the tarball |
| `test/toolchain.test.mjs` | 1 line (line 75): the exact list of direct dependencies gains `@electric-sql/pglite`. This is the only change to any existing test. Without it the base's own assertion fails on the new dependency (797 pass, 1 fail, as the tooling item recorded). |

New files (25):

| Path | Lines | Purpose |
|---|---|---|
| `vendor/npm/electric-sql-pglite-0.2.13.tgz` | binary, 5,536,055 bytes | embedded engine for offline tests |
| `src/persistence/contracts.ts` | 622 | shared types, constants, port and module interfaces |
| `src/persistence/jcs.ts` | 185 | RFC 8785 canonicalization, SHA-256 helpers, strict canonical parser |
| `src/persistence/limits.ts` | 229 | limits and bounded preflight checks |
| `src/persistence/authz.ts` | 158 | capability authorizer |
| `src/persistence/memory-store.ts` | 232 | in-memory store (reference adapter) |
| `src/persistence/postgres/index.ts`, `migrations.ts`, `sql.ts` | 407, 122, 128 | PostgreSQL adapter, migrations, transaction runner |
| `src/persistence/operations.ts` | 274 | durable operations service |
| `src/persistence/export.ts` | 309 | export, import, standalone archive reader |
| `src/persistence/index.ts` | 28 | public barrel, with compile-time checks of each module against its interface |
| `docs/persistence/README.md`, `limits.md` | 120, 78 | usage pages (how to call the module, limit table). Not architecture documents. |
| `test/persistence-{jcs,limits,authz,memory,postgres,operations,archive,integration,engine}.test.mjs` | 54, 284, 146, 79, 474, 269, 348, 166, 32 | nine suites |
| `test/support/persistence/conformance.mjs`, `pglite.mjs` | 399, 13 | store conformance suite run against both adapters; PGlite shim |

## 5. Choices

### Engine and the one new dependency

`@electric-sql/pglite` 0.2.13, as a devDependency only: PostgreSQL compiled to WebAssembly, run in-process, in memory or on a data directory. One package with no runtime, optional or peer dependencies; license Apache-2.0 (its README also names the PostgreSQL License for the PostgreSQL sources). Tarball 5,536,055 bytes, SHA-256 `85326b1c2dd82efba7ea1b55f19170cc633343bfee38bbd610665d0e36ec44fc`, integrity `sha512-YRY806NnScVqa21/1L1vaysSQ+0/cAva50z7vlwzaGiBOTS9JhdzIRHN0KfgMhobFAphbznZJ7urMso4RtMBIQ==`, byte-identical to the registry tarball and committed as an ordinary file under `vendor/npm/`.

Why this one: the tests need a real PostgreSQL SQL engine that runs offline with no server, keeps data on disk across a close and reopen, and rolls back like PostgreSQL. `pg-mem` was rejected: it is an emulation, memory only (no restart test), and brings 36 packages. Newer PGlite releases are 8 to 40 MB against 5.5 MB for 0.2.13.

There is no production dependency. The adapter takes an injected `SqlClient` (`query(sql, params)` and `transaction(fn)`), so `pg` is not required by Tessera. No wrapper for `node-postgres` is shipped (finding M1).

### Storage port and adapters

`Store` has `read(fn)` (one consistent snapshot), `transact(fn)` (one serialized transaction; commits only if `fn` resolves) and `close()`. It holds three append-only sequences, each numbered 1..n without gaps: record revisions, the operation ledger and history events, plus one head per subject. Appends check structure only (contiguous sequence, unique ids, events and ledger rows name stored revisions, record digest). All business rules (validation, authorization, expected heads, replay) are TypeScript in `operations.ts` and `export.ts`.

Two adapters pass the same conformance suite: `createMemoryStore()` and `openPostgresStore({ client })`.

### Migrations

TypeScript constants in `src/persistence/postgres/migrations.ts`. Version 1, `records-ledger-history`, creates `tessera_lock`, `tessera_revisions`, `tessera_heads`, `tessera_operations`, `tessera_events`. Plain DDL: tables, primary and unique keys, one foreign key, one check constraint. No triggers, functions, procedures, rules or sequences. Records, receipts and events are stored as RFC 8785 text, not `jsonb`, so bytes come back exactly.

`tessera_schema_migrations` records each version with its name and the SHA-256 of its SQL. Each migration runs in its own transaction, together with its record, under `pg_advisory_xact_lock`. Opening refuses, with an `integrity` error, a recorded migration whose checksum differs, a schema newer than the code, or a gap. `migrate: false` writes nothing and refuses a pending migration.

### Concurrency

- Writers: `SET TRANSACTION ISOLATION LEVEL READ COMMITTED`, then `LOCK TABLE tessera_lock IN EXCLUSIVE MODE` before anything is read. Writers are serialized across the whole database, so every head and reference check sees the previous writer's commit.
- Readers: one `REPEATABLE READ, READ ONLY` transaction per `read` callback; they take no lock a writer holds.
- SQLSTATE `40001` and `40P01` rerun the transaction from the start, three times by default, then `unavailable`.
- A connection lost at `COMMIT` is `unavailable` with the message that the outcome is unknown. It is never run again blindly: the operations service reads the ledger and returns the stored receipt if the commit did land.
- Driver error messages are dropped (they can quote parameters, so record content); only the SQLSTATE is kept.

### Durable operations

`write(actor, capability, request)` with `request = { operationRef, type, records, expectedHeads, evidenceRef? }`. `type` is `records.create` or `records.revise`. `expectedHeads` names exactly the subjects in `records`: `null` for a subject that must not exist, else its current head revision.

- The request digest is SHA-256 of the JCS form of `{ actorId, request }`, with a missing `evidenceRef` normalized to `null`.
- Same reference and same digest: the stored receipt, `replayed: true`. Same reference, different digest: `conflict` (`operation-ref-reused`).
- A head that is not the expected one: `conflict` (`stale-revision`, with expected and actual).
- Revisions, events and the ledger row are appended in one transaction.

Nine statuses, each error code mapping to exactly one:

| Status | Meaning | Error codes |
|---|---|---|
| `succeeded` | committed atomically | — |
| `pending` | the same reference and request is executing now in this process | `in-progress` |
| `partial` | a stored operation's effects fail verification | `incomplete` |
| `conflict` | stale head, existing revision, reused reference, non-empty import target | `stale-revision`, `revision-exists`, `operation-ref-reused`, `store-not-empty` |
| `timeout` | the caller's deadline passed; the outcome is unknown until `status(ref)` | `timeout` |
| `denied` | authorization refused | `denied` |
| `unavailable` | store unreachable, closed, or kept failing to serialize | `unavailable` |
| `invalid` | shape, record validation or a resource limit, before any write | `invalid-request`, `invalid-record`, `limit-exceeded`, `archive-invalid` |
| `failed` | unexpected error; the transaction was rolled back | `integrity`, `internal` |

`invalid` is an eighth non-success status beyond the seven the goal lists.

### Capability shape

```ts
interface Capability {
  id: string; actorId: string;
  actions: ("records.create" | "records.revise" | "archive.export" | "archive.import")[];
  recordTypes: "*" | RecordType[];
  subjects?: SubjectId[];        // 1..10,000; absent = any subject of an allowed type
  notBefore?: string;            // inclusive, ISO instant
  expiresAt?: string;            // exclusive
}
```

The host passes its grants to `createAuthorizer(grants)`. The authorizer keeps a frozen private copy of each, keyed by the identity of the original object, and a caller must present that original object: a copy with equal content, or a grant sent as JSON, is denied (`unknown-capability`). Editing the handle after it was issued also denies. Everything not matched exactly is denied, with one of ten reasons. The actor is `{ id }`, supplied by the host; nothing authenticates it yet, as scoped.

A write is authorized for every target before the store is touched (replays included) and again when its serialized transaction starts, so a write queued past its grant's expiry does not commit. Archive export and import need their own action, `recordTypes: "*"` and no subject list.

### History

One event per stored revision: `sequence`, `operationRef`, `actorId`, `capabilityId`, `type` (`record.created` or `record.revised`), `target` (`recordType`, `subjectId`, `revisionId`, `previousRevisionId`), `at`, `outcome`, `evidenceRef` (a URI of at most 512 characters, or `null`). Events hold identifiers only: no record content and no capability body. They are written in the same transaction as the revision.

### Export and import

`manifest.json` plus three JSON Lines files, each line `canonicalize(row) + "\n"`: `revisions.jsonl`, `operations.jsonl`, `events.jsonl`. `writeArchiveDir(dir, archive, "records")` writes the same bytes under the goal's names `records.jsonl`, `operations.jsonl`, `history.jsonl`; the reader accepts either. The manifest holds the format name and version, the row counts, and each file's line count, byte count and SHA-256. It carries no timestamp, so equal stores export equal bytes.

`readArchive` needs no database. It checks framing, canonical form, digests, sequences, predecessor chains, that every operation covers exactly its revisions and events, and it rebuilds each request digest. Import goes into an empty store only, in one transaction, and adds no rows of its own.

### Limits

| Limit | Default | Bounds |
|---|---|---|
| `maxRequestBytes` | 1,048,576 | one whole write request |
| `maxRecordsPerOperation` | 256 | `records` in one write, and `expectedHeads` entries |
| `maxRecordBytes` | 262,144 | one record as stored |
| `maxDepth` | 64 | nesting of arrays and objects |
| `maxValidationRecords` | 4,096 | records in one set given to Job 2's `validateRecordSet` (see M4) |

Sizes are UTF-8 bytes of the RFC 8785 form. A value equal to its limit is accepted and one more is rejected. `resolveLimits(overrides)` throws `RangeError` for an unknown name or a value that is not a positive safe integer. `write` checks counts, depth, request size and each record's size before it copies, digests, validates or opens a transaction; the measuring walk is iterative, does not sort, and stops once the cap is passed. `checkJsonText` bounds received text before parsing. Documented in `docs/persistence/limits.md`.

## 6. Check results

### `TESSERA_STRICT_RUNTIME=1 npm run check`

Run on 2026-12-24 by the write-up author, in a clone of `tessera-job3.bundle` (commit `a9f7b61`), with Node v24.21.0 and npm 11.19.0 first on `PATH`. Exit status 0. The checkout was clean afterwards (`git status --porcelain` empty). Lines from the output, directory prefixes replaced by placeholders:

```text
[check] node v24.21.0, suites: test/acceptance.test.mjs test/canonical-artifact-events.test.mjs … (33 suites)
[check] install: node <runtime>/package/bin/npm-cli.js run install:offline
[check] typecheck: node <runtime>/package/bin/npm-cli.js run typecheck
[check] build: node <runtime>/package/bin/npm-cli.js run build
[check] test: node --import <offline-network-guard> --test --test-reporter=spec … --test-reporter=tap …
ℹ tests 952
ℹ suites 13
ℹ pass 952
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
[check] OK: 952 tests passed (952 pass, 0 skipped, 0 todo) in 33 suite(s)
```

952 = 797 + 155. The nine new suites run alone give `tests 155, pass 155, fail 0, skipped 0`; the 24 base suites are unchanged except the one line in `test/toolchain.test.mjs`, so all 797 Job 1 and Job 2 tests are in the run and pass. The install step is the base's own offline install from `vendor/npm`; the tests ran under the base's network guard.

This is one run on one Linux x64 machine. It is not hosted CI.

### What the workers reported on the way

Each wave item ran the same strict check on base + overlay through `tools/gate.mjs`. Reported totals grew with the work: 798 (tooling, API), 804 (JCS), 808 (authz), 832 (memory), 875 (limits), 885 (operations, archive), 924 (PostgreSQL), 948 in 33 suites (integration), 952 (repair, in `review/FIXES.md`). All exit 0 with 0 skipped. Two items reported an earlier failed run each (integration: 946 of 948 from two faulty new assertions; repair: a TypeScript error at `operations.ts:116`), both fixed before their final run.

### Probes I ran against the built module

A script of my own, in scratch and not delivered, on `dist/persistence/index.js` with PGlite on a data directory:

| Probe | Result |
|---|---|
| create, close the store, reopen the directory, send the same request | `succeeded`, `replayed: true`, receipt JCS-equal to the first |
| same reference, different `evidenceRef` | `conflict` / `operation-ref-reused` |
| revise with a stale expected head | `conflict` / `stale-revision` with expected and actual; row counts unchanged; `status` = `unknown` |
| two revisions of one head sent at once | one `succeeded`, one `conflict` / `stale-revision` |
| copied grant; no capability; another actor's id | `denied` (`unknown-capability`; `denied`; `actor-mismatch`); row counts unchanged |
| `timeoutMs: 0` | `timeout`, then `status` = `pending`; the write committed afterwards |
| write after `close()` | `unavailable` |
| 2 records with `maxRecordsPerOperation: 1` | `invalid` / `limit-exceeded` `{limit, max: 1, actual: 2}` |
| export from PGlite, write both directory layouts, read back without a database | manifest and all three files identical; SHA-256 of files on disk match the manifest |
| import into an empty memory store, export again | byte-identical archive; second import → `conflict` / `store-not-empty`; the original request replays on the restored store |
| RFC 8785 number and string sample; member sort sample; `5e-324`, `1.7976931348623157e+308`, `1e+21`, `1e-7`, `-0` → `0` | as RFC 8785 gives them |
| `NaN`, `Infinity`, lone surrogate, `undefined`, bigint; duplicate names, unsorted names, `1.0`, `"\u0041"` in canonical text | all rejected |

## 7. Review of the final code against items 1–7

**Who reviewed.** The plan was a separate reviewer (`final-review`) on the frozen tree. It did not run. This review is mine, as orchestrator: I wrote the briefs and no code. I read `contracts.ts`, `operations.ts`, `authz.ts`, `jcs.ts`, `limits.ts`, `export.ts`, `memory-store.ts` and all of `postgres/` in full at tree `f72df76`, read the test titles and two tests in detail (process kill, two stores on one database), and ran the check and the probes above. Two earlier reviews by workers are on the trunk: `review/integration.md` (by the integration item) and `review/FIXES.md` (by the repair item, which fixed three issues: grants rechecked at transaction start, receipts verified against complete events and record bytes, dynamic proxies rejected in preflight).

**Open blockers = 0.** I found no place where the code fails an item's stated requirement under the tests and probes run. Four major findings limit what has been shown or cover a reading of the goal the owner may hold; they are the owner's call.

Severity: *major* = a gap between what is shown and what production use needs, or a goal reading not covered; *minor* = a bounded weakness or an undocumented edge.

### Item 1 — Persistence: met, with M1

Port, two adapters, checksummed transactional migrations, atomic appends, snapshot reads and a defined writer order are all present and tested. No trigger, function or procedure exists (the migration test also asserts the schema holds tables only); `jsonb` is avoided. Tests run offline from `vendor/npm`. Restart: data survives closing and reopening the directory. Recovery: a child process is killed with `SIGKILL` inside an open transaction; after reopening, the committed operation is whole and the open one is gone.

- **M1 (major). The adapter has never run against a PostgreSQL server.** PGlite has one connection. The lock statements, their order and the results are tested, but one transaction waiting on another's lock, a reader running beside an open writer, and real `40001`/`40P01` errors (injected in tests) are not observed. The "two stores on one database" test shares one client. No `node-postgres` wrapper is shipped: the host must supply a `SqlClient` whose `transaction` pins one connection. Crash durability of a server (`fsync`, WAL) is not shown either; the kill test is PGlite on a local directory.
- m1 (minor). Append-only is enforced by the adapter (it issues no `UPDATE` or `DELETE` on revisions, operations or events), not by the database, since triggers are excluded and no role setup is given. A role with direct SQL can change rows. A changed record is caught on read by its SHA-256; a changed event or ledger row is caught by receipt verification (`partial`).
- m2 (minor). The memory store accepts a revision row whose `subjectId` or `recordType` disagrees with its record; the PostgreSQL adapter refuses it. Only code that calls the port directly can produce such a row.
- m3 (minor). Writers are serialized database-wide and there is no `lock_timeout`: a stuck writer blocks the rest until the host's own timeout. A caller sees `timeout` while its work stays queued.

### Item 2 — Durable operations: met, with M2

Replay, conflict on reuse and expected-revision preconditions work and are tested, including across a restart and for a lost `COMMIT` response. All seven named statuses are distinct and each is reached by a test.

- **M2 (major). `pending` and `timeout` are not durable states.** `pending` is a map inside one service instance. A second process, or the same process after a restart, reads `unknown` for a reference in flight until its transaction commits. Nothing is written when a write starts: only successful operations enter the ledger, so a reference whose write failed, was denied or conflicted is free to be used for a different request afterwards. `partial` arises only when a stored receipt fails verification (tampering or corruption), since a write is one transaction. This is consistent, and it is documented in `docs/persistence/README.md`, but it is narrower than a durable operation state machine.
- m4 (minor). The digest includes the actor id, so the same request under the same reference from another actor is a `conflict`. A replay needs a grant valid now: with an expired grant the caller gets `denied` for an operation that did commit. `status(ref)` takes no actor.

### Item 3 — Authorization: met

Every write through `createOperations` and `createArchiveService` takes an actor and a capability, and denial is the default. Denied and failed writes leave nothing: the probes and tests compare row counts, and the transaction rolls back as a whole. Authorization runs before any store access and again inside the transaction. No login, session or identity provider was added.

- m5 (minor). The boundary is those two services. `Store.transact`, `Store.read` and `status(ref)` take no actor: the host must keep them private, as the README says. There is no revocation short of expiry or building a new authorizer. Reads are not scoped.

### Item 4 — Operation history: met for state changes, with M3

One event per stored revision with all seven required fields, in the same transaction as the change, gapless, surviving restart and a killed process, restored exactly by import. No record body or grant content is copied in.

- **M3 (major). History records successful state changes only.** `outcome` is always `"succeeded"`. A denied, failed, conflicting or timed-out attempt leaves no durable event. This matches "event per state change", and the contract says so, but there is no audit trail of refused attempts, and the `outcome` field cannot distinguish anything yet. An import adds no event either (so a restore is not visible in the restored history; that is what keeps re-export byte-identical).
- m6 (minor). Actor ids, capability ids, subject ids and evidence URIs are stored verbatim. Keeping secrets and signed links out of them is the caller's duty, stated in the README; nothing checks it.

### Item 5 — Canonical JSON: met

UTF-16 code-unit member ordering, RFC 8785 string escaping, ECMAScript number serialization, `-0` → `0`, rejection of non-finite numbers, lone surrogates, sparse arrays, accessors, symbols, non-plain objects and cycles. No Unicode normalization, as the RFC requires. The canonical parser rejects duplicate names at any depth and any non-canonical text. The digest and the comparison of requests both go through it; the memory store was switched to the shared implementation.

- m7 (minor). `canonicalize` recurses. Called on its own with very deep input it throws `RangeError`, not `PersistenceError`. The write and import paths bound depth to 64 first.

### Item 6 — Export and import: met

JCS JSON Lines with a SHA-256 manifest covering all revisions, the ledger (so replay works after a restore) and all events. Import into an empty store reproduces it: memory → PGlite → memory is byte-identical in the tests, PGlite → memory in my probe. Reading and verifying an archive imports nothing from PostgreSQL. A failure mid-restore rolls back; two racing restores check emptiness under the writer lock.

- m8 (minor). An archive is held in memory as strings, and `readArchiveDir` reads each file whole before any size check. Per-line, per-record and per-operation limits apply; there is no limit on total archive size. The manifest's hashes show consistency, not origin: nothing signs the manifest. The default file names are `revisions.jsonl` and `events.jsonl`; the goal's "records" and "history" names are the optional second layout, and the two layouts' manifests differ in those names.

### Item 7 — Resource limits: met for the write path, with M4

Request size, record count per operation and stored record size are configurable, documented, and tested at the limit and one past it, through `write` and through import. They are checked before copying, canonicalizing, validating or opening a transaction.

- **M4 (major). The bound on Job 2's sort is opt-in.** `checkValidationRecords` (count, then each record's size) exists and is boundary-tested, but nothing calls it: Job 2's `validateRecordSet` is unchanged, to keep Job 2 behavior, and the write path does not call `validateRecordSet` at all. It validates each record on its own and checks predecessors, and does not resolve references between records. A host that calls `validateRecordSet` directly is as unbounded as before unless it calls the new check first.
- m9 (minor). Limits act on a request that is already an object in memory. `Object.keys` on a huge object runs before the byte cap can stop it; `checkJsonText` on the raw text is what bounds that, and no entry point that receives raw text exists yet. In my probe an array `Proxy` passed as `records` was rejected as `invalid-request` with nothing stored, but its `get length` and `getPrototypeOf` traps ran first, so "no caller code runs before rejection" holds for getters and iterators, not for every proxy trap.

### Constraints

- No new architecture documents: two usage pages under `docs/persistence/`; `docs/architecture/` untouched.
- Job 1 and Job 2 behavior: no source file outside `src/persistence/` is changed; 797 base tests pass.
- Dependencies: one devDependency, justified above; no production dependency.
- No blockchain, token, external service, discovery, intake, admission or storage-network code.

## 8. Acceptance, line by line

| Acceptance | Evidence |
|---|---|
| Records and history survive restarts | `postgres store: records, operations and events are the same after the directory is reopened`; my reopen probe |
| Atomicity, recovery and concurrency tested | rollback and fault tests in the conformance suite on both adapters; `after a process is killed inside a transaction…`; `two stores on one database write concurrently without a gap or a lost update`; `two services serialize competing branches…`; `lost commit response reconciles by receipt…`. Concurrency is single-connection only (M1). |
| Every write authorized | `deny the entire batch before any storage access, including replay`; `grant expiry while queued prevents publication`; `archive: authorization precedes parsing, reading and writing`; `archive: expired restore authority is checked again inside the transaction` |
| Replay and conflict tested | `opaque keys, ordered receipt, minimal history, normalized digest and replay after revision`; `concurrent retries through separate services publish one receipt and one event`; `archive: restored receipts replay through the operations service` |
| Export round-trips byte for byte | `archive: memory to PGlite to memory preserves exact bytes`; `archive: … directory preserves bytes…` for both layouts; my probe |
| Limits tested at their boundaries | `exact UTF-8 request, record and count boundaries through write`; `write and archive use the same inclusive byte and count limits`; `archive: exact configured limits round trip, one less fails and oversized text fails before parsing`; `test/persistence-limits.test.mjs` |

## 9. What is missing or not shown

1. `tessera-job3.bundle`, `tessera-job3.patch` and `SHA256SUMS` as files. Section 3 rebuilds them; the SHA-256 values there are of my build and were not produced by a second machine.
2. A review by a party with no part in the goal. Section 7 is the orchestrator's.
3. Any run against a PostgreSQL server, any multi-connection test, and server crash durability (M1).
4. Durable pending state and a durable record of refused or failed attempts (M2, M3).
5. An enforced bound on Job 2's `validateRecordSet` (M4).
6. A `node-postgres` wrapper; a streaming archive reader; a total archive size limit; a signed manifest.
7. The `repair` target's confirmation on a second machine. Its changes are on the trunk and are in the tree I checked (952 of 952), but the plane's re-check of it had failed once with `review/FIXES.md: missing` and was still open.
8. One note carried from a worker: Job 1's AC-12 memory test measured about 19 MiB of growth against its 24 MiB limit on that worker's machine. It passed in every run reported here, but the margin is the base's, and a different host could trip it.

Not claimed: hosted CI success. Not done: any push, pull request or merge on `khaed1/Tessera`.

## 10. Results this report rests on

- `tooling/tooling`: overlay tooling, the PGlite dependency, the `toolchain.test.mjs` line, first strict check (798).
- `ep2-delivery-feasibility/delivery`: base tree and history size, tarball digests and license, and the finding that an incremental bundle fails `git bundle verify` in an empty repository, which is why the bundle carries full history.
- `ep2-baseline-integration/integration`: map of the base's record types and validators. The plane's source check flagged this result; nothing stated above depends on it without having been read in the code.
- `tessera-r4/api`, `jcs`, `limits`, `authz`, `memory`, `postgres`, `operations`, `archive`, `integrate`, `release-tool`: the ten landed targets, each with its gate result and stated gaps, which sections 5 to 7 carry forward.
- Trunk files `review/integration.md` and `review/FIXES.md` at `4878620`.
- My own runs on 2026-12-24: `git ls-remote`, `tools/release.mjs ids | build | verify`, the strict check on the restored bundle, the new suites alone, and the probes in section 6.

Goal size used: 18 of 50 items, 5 of 5 episodes.
