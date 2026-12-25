# Tessera Job 4 — Discovery + CLI Inspect: delivery report

## 1. Status

The work is one frozen commit on top of the requested base, packaged as a bundle, a patch and checksums, with two independent reviews.

- **Built:** a read-only discovery API on both store adapters, a derived lookup index kept in the write transaction, cursor pagination, and a new `inspect` CLI. `verify` is untouched and there is no new dependency.
- **Live PostgreSQL suite:** `npm run test:postgres` exits 0 with 63 of 63 passing on PostgreSQL 17.5.
- **Strict check is not green:** `TESSERA_STRICT_RUNTIME=1 npm run check` exits **1** with 1229 of 1230 passing. The one failure is the unchanged `test/pg-client-socket.test.mjs`, which fails the same way on the base commit (1098 of 1099) on every machine that ran it.
- **Review:** no Critical or High finding. Three Medium and nine Low findings are open in the frozen commit; no episode was left to repair them.
- **The Medium that touches a stated requirement:** on a live PostgreSQL 17.5 server, an incoming-reference lookup returned correct pages but examined rows in proportion to store size. "No unbounded scans" is therefore not shown for that query on a live server.
- **Hosted CI:** none was run or consulted. Every result here is from workers' local machines.

## 2. The delivered files

This write-up step can write only this file, so the release files are attached by reference. They are committed in the goal's repository, the trunk:

- Repository: `https://github.com/identity-md-launches/goal-3897-tessera-job-4.git`
- Commit: `36ddf7f30d44074b930519ca0bc0c09b30b6cf2b` (`main` and `HEAD` when I checked)
- Folder: `delivery/job4-final/`

| File | Bytes | SHA-256 |
|---|---:|---|
| `tessera-job4.bundle` | 64,067 | `c3c7cf5d5a3fea942ae6f725ecb3dffa7543cc08ce10fbf0101c6a1648912105` |
| `tessera-job4.patch` | 200,626 | `003d0e8e9a81d339a99bcf73ab60123d886e8edab81fa04a463e8847aac063ca` |
| `SHA256SUMS` | 171 | `81ba1466126621bb227e5b92d2dd428e7677a7b3a2cf269f15b621f24b393007` |
| `review-store.md` (independent review, store and upgrade) | 17,502 | `707a49668d30cc1988583ac3f0b7ce38f48ef495ac044e4c75f5f13bd1993d38` |
| `review-cli.md` (independent review, CLI, docs, tests) | 17,168 | `498e274be867df2658b6a4b392c1b3a4842ac7866a7067b2289f98311a575480` |
| `report.md` (validation run on the frozen commit) | 9,579 | `61e3dd4e617738949be301b571088e54cefce32a706ab3e8e632d190bd09867d` |
| `manifest.json` (packaging record) | 8,326 | `003beef1969a1ed9a57998d208e4f25db82e7ed5b3ce35b795536bf26958e621` |

`SHA256SUMS` contains exactly the first two rows.

Two things in that repository are not the product and should not be used as it:

- **The trunk's own commits.** The trunk holds only the 29 changed files as an overlay, and its history is the goal's working history. The product commit exists only inside the bundle.
- **`delivery/job4/`.** It holds the bundle and patch of an earlier candidate, `351c5de`, which the frozen commit replaced after review (section 8).

To take the commit, in a clone of `https://github.com/khaed1/Tessera` that has the base:

```sh
sha256sum -c SHA256SUMS
git bundle verify tessera-job4.bundle
git fetch tessera-job4.bundle refs/heads/job4
git rev-parse FETCH_HEAD   # 4e5fe678f63626b99fc10d405aeb4aab93f8c8ca
```

`git am tessera-job4.patch` on the base gives the same tree. Its commit ID equals the frozen one only with the original committer identity and date.

## 3. Commit identity

| Object | Commit | Tree |
|---|---|---|
| Base, `main` of `khaed1/Tessera` | `6edf37569d49f2f3fce18c3f9250a36b40b52e55` | `e75c05e7d82a05134905843a507532f90ca0eef7` |
| **Frozen product commit** | `4e5fe678f63626b99fc10d405aeb4aab93f8c8ca` | `447d2c2f4d21cdcaffdc95ce9b64928254f7ab3a` |

- **Parent:** the base, and only the base.
- **Message:** `Add public indexed discovery and read-only inspect CLI for stored records`, one line, no body, no trailers.
- **Size:** 29 files, 3,396 insertions, 80 deletions.

Both base IDs were confirmed before any work and again in every later step. `refs/heads/main` of the upstream repository still pointed at the base when I wrote this.

**Freeze, then package.** The commit ID was fixed before the last wave started, and every item of that wave was given the ID to reproduce. The packaging item then built the bundle, the patch and `SHA256SUMS` in one pass from that ID (`discovery-final/package`).

**What I re-checked while writing this**, in a scratch clone of the trunk at `36ddf7f` and of the base:

- `sha256sum -c SHA256SUMS` passes for both files, and sizes and hashes equal the manifest.
- `git bundle verify` passes. The bundle carries one ref, `refs/heads/job4`, at the frozen commit, and requires only the base.
- Fetching the bundle gives the commit, tree, sole parent and message above. `git interpret-trailers --parse` prints nothing, `git diff --check` is clean and `git fsck --strict` passes.
- `git am` of the patch on the base gives tree `447d2c2f…` with a clean work tree.
- The 29 product files on the trunk are byte-identical to the frozen commit's.
- `review-store.md` and `review-cli.md` on the trunk are byte-identical to the results I was handed. `report.md` there differs from its result only by the result's 14-line item header.

**How the commit object was made.** I assembled it as the orchestrator, by a recipe the last wave's items each replayed to the same ID: the trunk's 28 product files over the base, plus a two-line change to one test fixture that the author of the PostgreSQL repair had specified (section 4). I wrote no other line of it. The commit's author and committer metadata are carried over from the earlier candidate's commit, with both dates set to Unix time 1798228314 (2026-12-25T19:51:54Z).

## 4. Changed files (29)

| | Path | + | − |
|---|---|---:|---:|
| M | `docs/persistence/README.md` | 92 | 5 |
| M | `package-lock.json` | 1 | 0 |
| M | `package.json` | 2 | 0 |
| A | `src/cli/inspect-options.ts` | 125 | 0 |
| A | `src/cli/inspect.ts` | 170 | 0 |
| M | `src/persistence/contracts.ts` | 56 | 0 |
| A | `src/persistence/discovery-memory.ts` | 140 | 0 |
| A | `src/persistence/discovery.ts` | 167 | 0 |
| M | `src/persistence/index.ts` | 1 | 0 |
| M | `src/persistence/memory-store.ts` | 20 | 3 |
| A | `src/persistence/postgres/discovery.ts` | 271 | 0 |
| M | `src/persistence/postgres/index.ts` | 14 | 64 |
| M | `src/persistence/postgres/migrations.ts` | 67 | 2 |
| A | `src/persistence/postgres/rows.ts` | 66 | 0 |
| A | `src/persistence/references.ts` | 137 | 0 |
| A | `test/discovery-compat.test.mjs` | 259 | 0 |
| A | `test/discovery-fold.test.mjs` | 127 | 0 |
| A | `test/discovery-memory.test.mjs` | 199 | 0 |
| A | `test/discovery-postgres.test.mjs` | 239 | 0 |
| A | `test/discovery-references.test.mjs` | 144 | 0 |
| A | `test/discovery-upgrade.test.mjs` | 260 | 0 |
| A | `test/inspect-options.test.mjs` | 133 | 0 |
| A | `test/inspect.test.mjs` | 263 | 0 |
| M | `test/persistence-postgres.test.mjs` | 10 | 2 |
| M | `test/postgres/concurrency.test.mjs` | 2 | 2 |
| M | `test/postgres/conformance.test.mjs` | 38 | 1 |
| M | `test/support/persistence/conformance.mjs` | 2 | 0 |
| A | `test/support/persistence/discovery-conformance.mjs` | 389 | 0 |
| M | `test/toolchain.test.mjs` | 2 | 1 |

- **Dependencies:** none added or upgraded. `package.json` gains the `inspect` bin entry and an `inspect` script; `package-lock.json` gains the same bin entry. `vendor/` is unchanged.
- **Not in the diff:** `src/cli/verify.ts`, `src/contracts/`, the authorizer, `operations.ts`, `export.ts`, `scripts/`, `tsconfig.json`.
- **Existing interfaces:** `contracts.ts` has additions only. `StoreReader.discover` is optional, so an existing third-party reader still satisfies the type. The 64 lines removed from `postgres/index.ts` are private row helpers moved to `postgres/rows.ts`, their imports, and the revision insert statement, which now also writes `index_version`.
- **Existing tests touched (5 files):** none removes, renames or skips a test.
  - `persistence-postgres`: the expected table list is split into a v1 list and a v2 list.
  - `toolchain`: the bin expectation gains `inspect`.
  - `postgres/conformance` and the shared conformance helper: they register the new discovery cases.
  - `postgres/concurrency`: its raw-SQL retry fixture supplies the new required column `index_version`; the assertions are unchanged. This is the two-line change named in section 3.
- **Docs:** only the existing `docs/persistence/README.md` changes. No new document.

## 5. What was built

### Read API

`discover(reader, query)` and `prepareDiscovery(query)` are exported from `src/persistence/index.ts`. Both adapters implement `StoreReader.discover`. A reader without it gets an `unavailable` error, never a scan. No grant, login or capability is involved, and write authorization is unchanged.

| Query | Returns |
|---|---|
| `head` by subject ID | the subject's current revision |
| `revision` by revision ID | that exact revision, superseded ones included |
| `history` by subject ID | every revision of the subject, oldest first, head included |
| `type` by record type | current heads of that type |
| `name` with `match: "exact"` or `"insensitive"` | every model head whose `name` or `alternativeNames` matches, once each, no ranking |
| `outbound` by subject or revision | references recorded in the head, or in that revision |
| `inbound` by subject or revision | references to that literal target, from any revision |

- **Names.** Exact matching is NFC only. Insensitive matching applies NFC, lowercase, uppercase, lowercase, NFC to both the stored names and the query, in one shared function. It joins Σ, σ and ς, and ß, ẞ and SS. It also joins dotless ı with i and the ligature ﬁ with fi. Accents stay significant. There is no fuzzy matching.
- **References.** One hop per call. Each link names the source subject and revision, the field as a JSON Pointer such as `/modelId`, and the target kind and ID. Only references written in the canonical record are followed. The target need not be stored, and nothing is resolved transitively.

### Index

Canonical revision rows remain the only source of truth. Everything below is derived from them.

- **Memory adapter:** ordered postings in maps, read by binary search. Staged state is published only when the transaction succeeds.
- **PostgreSQL adapter, migration v2** (v1 and its digest are unchanged):
  - `tessera_history`, an index on revisions by subject and sequence;
  - `tessera_types`, an index on heads by record type and sequence;
  - `tessera_names`, keyed by match mode, name key and sequence;
  - `tessera_links`, keyed by sequence and ordinal, with `tessera_inbound` on target kind, target key, sequence and ordinal;
  - `tessera_discovery`, one row holding `updated_at` and `indexed_through`.
- **Same transaction.** `appendRevisions` writes revisions, heads, name keys, links and the watermark together. Archive import uses the same call, so an imported store is indexed as it is restored.
- **Rebuild.** The v2 migration backfills from stored revisions, 100 per batch, under the writer lock, and records the migration in the same transaction. `rebuildDiscoveryIndex(client)` replays names, links and state from stored revisions on demand.
- **Old writers are fenced.** v2 adds a required column, `tessera_revisions.index_version`, with no default. A store handle opened by pre-v2 code can still read, but its appends are refused by the database, so no revision can skip the index.
- **Read guards.** Each discovery read compares the index watermark with the last stored sequence in one statement and fails with `integrity` on any difference. Heads and outgoing links are checked against the canonical rows they came from.

### Pagination

- Default page size 25, allowed range 1–100. Point lookups (`head`, `revision`) take no page options.
- Order is ascending stored revision sequence, then the one-based reference ordinal for links.
- The cursor is exclusive: it resumes after the last item returned. One extra row is fetched to decide whether `nextCursor` is a token or `null`, so a last page that exactly fills its limit ends with `null`.
- A cursor is bound to the normalized query, not to the page size. A cursor from another query, or a tampered one, is refused. It carries no authority.
- A cursor does not freeze a snapshot. Each call reads one consistent snapshot, and a write between calls can appear on a later page.

### `inspect` CLI

The first line below is the CLI's usage line; the rest summarises `--help`.

```
Usage: inspect (--archive DIR | --postgres) QUERY [--json]
  --subject ID | --revision URN | --subject ID --history | --type TYPE
  --name NAME [--ignore-case] | (--incoming | --outgoing) (--subject ID | --revision URN)
  paged queries: --cursor TOKEN, --limit N (1–100, default 25)
```

- **Sources.** `--archive DIR` reads an export directory, validates it, and builds a temporary in-memory index; it needs no restore grant and writes nothing. `--postgres` takes its connection URL from `TESSERA_PG_URL`, never prints it, never runs migrations, and reads in a read-only snapshot.
- **Exit codes.** 0 is success, including an empty result, help and version. 4 is bad usage or malformed input. 5 is an archive or store failure. With `--json`, a failure also prints `toolId`, `reasonCode` and `exitCode` on stdout.
- **Wording.** Every result ends with "Record validity implies no verification, admission, trust, availability or ranking." An empty result prints "not in this store". The CLI reviewer found no "does not exist" wording in any captured output.
- **Index freshness.** Every result, empty ones included, shows `index.indexedThrough` (the last indexed revision sequence) and `index.updatedAt` with its time basis. For an archive that is the last ledger operation's commit time, labelled `source-ledger`. For PostgreSQL it is the time of the last index write, labelled `index`.

Output of the frozen commit's CLI on a four-revision export I built for this write-up. A miss:

```
toolId: tessera/0.1.0
source: archive
index.indexedThrough: 4
index.updatedAt (source-ledger time): "2026-01-01T00:00:00.000Z"
not in this store
nextCursor: null
Record validity implies no verification, admission, trust, availability or ranking.
```

Incoming references to a model (same header, then):

```
Reference
  sequence: 2
  ordinal: 1
  subjectId: "urn:tessera:model-version:00000001-0000-4000-8000-000000000001"
  revisionId: "urn:tessera:revision:00000002-0000-4000-8000-000000000002"
  field: "/modelId"
  kind: "subject"
  id: "urn:tessera:model:00000001-0000-4000-8000-000000000001"
```

## 6. Goal items against evidence

| Goal item | State | Evidence |
|---|---|---|
| Head, revision and history lookups | Done | Shared conformance cases on memory, PGlite and live PostgreSQL; the store reviewer saw history `[1, 2]` against head `[2]` |
| List by type; names exact or case-insensitive; every match returned | Done | `test/discovery-fold.test.mjs` and conformance; the store reviewer saw one hit per head for Σ, σ, ς, Straße, STRAẞE, strasse |
| References both directions, one hop, field named | Done | The store reviewer derived 208 expected reference occurrences from 45 fixtures of all 11 record types; both adapters agreed in both directions |
| No unbounded scans, derived index in the write transaction | Done, with one open Medium | Index paths exist and are tested on PGlite. On a live server the incoming-reference query chose a plan that filters rows in proportion to store size (finding M-1) |
| Index rebuilt by migration and after import | Done | Migration backfill tested across the 100-row batch boundary with rollback and resume; import rebuild in conformance; a live import of 3,000 revisions gave the same name result as its source |
| Cursor pagination, default and maximum, boundaries | Done | The shared conformance case walks pages at changing limits up to 100 and refuses limits 0, 101, 1.5 and a string; the CLI reviewer walked 117 heads as 25+25+25+25+17, as 117 single pages and as 100+17 |
| Reads public, write authorization unchanged, no redaction rules | Done | No authorizer, operations or export file in the diff; the CLI needed no grant for any query |
| `inspect` bin after `verify`, archive or `TESSERA_PG_URL`, text and JSON, usage errors | Done, with one open Medium | 22 URL shapes scanned for leaked connection text with no hit. A malformed ambient `PGPORT` breaks the exit contract (finding M-2) |
| `verify` unchanged | Done | `src/cli/verify.ts` not in the diff |
| Output wording, "not in this store", index time shown | Done | Section 5; the CLI reviewer found repeated output byte-identical in text and JSON, and the archive files unchanged after 274 invocations |
| All 1099 tests kept | Kept by name; not all passing here | 0 base cases missing and 131 added, by name and multiplicity, in two separate comparisons. 1098 pass; the 1099th fails on the base too |
| `npm run test:postgres` live | Done | 63 of 63 on PostgreSQL 17.5, twice, by different workers |
| One commit on `6edf375`, no trailers; bundle, patch, SHA256SUMS | Done | Sections 2 and 3 |
| Independent review, findings by severity | Done | Section 8 |

## 7. Test results on the frozen commit

All runs used Node 24.21.0, npm 11.19.0 and the vendored offline install, on clean checkouts of the frozen commit and of the base.

| Run by | Target | Command | Exit | Tests | Pass | Fail | Skip |
|---|---|---|---:|---:|---:|---:|---:|
| validation (`discovery-final/report`) | frozen | `TESSERA_STRICT_RUNTIME=1 npm run check` | **1** | 1230 | 1229 | 1 | 0 |
| validation | base | same | **1** | 1099 | 1098 | 1 | 0 |
| store review (`discovery-final/review-store`) | frozen | same | **1** | 1230 | 1229 | 1 | 0 |
| store review | base | same | **1** | 1099 | 1098 | 1 | 0 |
| CLI review (`discovery-final/review-cli`) | frozen | same | **1** | 1230 | 1229 | 1 | 0 |
| validation | frozen | `npm run test:postgres` | 0 | 63 | 63 | 0 | 0 |
| validation | base | same | 0 | 49 | 49 | 0 | 0 |
| store review | frozen | same | 0 | 63 | 63 | 0 | 0 |

The three strict runs agree with each other. The CLI reviewer had no PostgreSQL server and ran no live suite.

**Server version.** `SHOW server_version` returned **17.5** in both live runs. The server was a disposable local `@embedded-postgres/linux-x64@17.5.0-beta.15`, started and deleted per run. It is a test fixture, not a dependency of the commit.

**The one strict failure.** `test/pg-client-socket.test.mjs` fails at file level: the Node process aborts with a native assertion, `(env_->execution_async_id()) == (0)` in `InternalCallbackScope::Close()` at `src/api/callback.cc:165`.

- The test file and `src/persistence/pg-client.ts` are byte-identical in the base and the frozen commit.
- The base aborts the same way, in isolation and inside the full check, on every machine that ran it during this goal.
- In every strict run the install, typecheck and build steps completed before the test step failed. The CLI reviewer counted 44 suites, with the other 43 passing.
- Workers attribute it to their sandboxes, which refuse the Unix socket the test listens on. Nobody confirmed the cause, and no run of this goal has seen the strict check exit 0, on the base or on the frozen commit.
- No test was changed, filtered or skipped to get around it.

**Added tests.** 131 cases over the base's 1099 in the offline check, and 14 over the base's 49 in the live suite. They include the shared discovery conformance cases, which run on the memory store, both PGlite modes and live PostgreSQL, and the CLI suites, which spawn `inspect` against archive directories.

**My own run, for what it is worth.** I replayed the bundle and ran `npm run install:offline`, `npm run build` and `node --test` on the eight discovery and inspect suites: all exit 0, 81 of 81 passing. This machine has Node 24.22.1 and npm 11.19.1, not the pinned versions, so this is neither of the two requested checks and I ran neither of them.

## 8. Independent review

Two reviewers each reviewed the frozen commit `4e5fe678…`, tree `447d2c2f…`. Each opens with a declaration that they wrote no part of it. Each rebuilt the commit from the pinned inputs, got the same commit and tree IDs, and read and ran it. The full reviews, with reproductions and line references, are the two review files in section 2.

- **Store and upgrade** (`discovery-final/review-store`): no Critical or High; one Medium, one Low.
- **CLI, docs and tests** (`discovery-final/review-cli`): no Critical or High; one Medium, seven Low.
- **Validation** (`discovery-final/report`): a third worker, who also declares writing none of the commit, ran the suites and probes and reported one Medium and two Low.

The non-authorship declarations are the workers' own statements; I cannot check from here which wallet wrote which earlier wave.

### Open findings in the frozen commit

**Critical:** none. **High:** none.

**Medium**

| # | Finding | Where | Source |
|---|---|---|---|
| M-1 | **Incoming-reference lookup can examine rows in proportion to store size on live PostgreSQL.** With 5,000 and 10,000 heads citing two targets in blocks, PostgreSQL 17.5 walked `tessera_links_pkey` and discarded 2,500 and 5,000 rows to return a 26-row first page. Results were correct. The `tessera_inbound` index exists but the planner did not choose it. The PGlite plan tests show a seek is available, not that it is used. | `src/persistence/postgres/discovery.ts:237-243`, `migrations.ts:72-80` | store review |
| M-2 | **A malformed ambient `PGPORT` breaks the exit-code contract.** With no port in `TESSERA_PG_URL` and `PGPORT=notaport`, `inspect` waits about 30 seconds and exits **13** with Node's "unsettled top-level await" warning and no JSON error object. A valid `PGPORT` is honoured, although the README says only the URL is used. No connection detail is printed. Workaround: put the port in the URL or unset `PGPORT`. I reproduced this on the replayed commit: exit 13 after 30.2 s. | `src/cli/inspect.ts:52-69` | validation |
| M-3 | **Archive mode replays the whole export on every call, and the 256 MiB cap is a size check before reading.** Paging through N pages costs N full validations and rebuilds. Peak memory is a multiple of the file size and was not measured. A directory that grows between the size check and the read is read in full. | `src/cli/inspect.ts:36,71-99` | CLI review |

**Low**

| # | Finding | Source |
|---|---|---|
| L-1 | Index rows deleted by hand in the database (a name posting, an incoming-link posting, a head row in a type listing) give a shorter or empty page with exit 0 and "not in this store". The watermark check proves progress, not completeness. Normal writes, imports and migrations did not cause this. | store review, validation |
| L-2 | `rebuildDiscoveryIndex` repairs names and links but is exported only from the PostgreSQL module, is not in the docs or the CLI, and does not restore a missing head row. | validation |
| L-3 | Damaged archive content exits 4 with the usage line, the same as a mistyped flag. This is the documented behaviour; a distinct reason code would tell the two apart. A transient read error could be reported the same way (not triggered). | CLI review |
| L-4 | For PostgreSQL, `index.updatedAt` is the wall-clock time of the last index write or rebuild, so after an import or a rebuild it shows that time. `indexedThrough` is the dependable coverage signal. The README does not say so. | CLI review, validation |
| L-5 | Case folding limits are undocumented: İ (U+0130) does not match i, there is no compatibility (NFKC) folding, and stored keys depend on the Unicode tables of the Node that wrote them. | CLI review |
| L-6 | A multi-host `TESSERA_PG_URL` without ports passes validation and fails later with exit 5, not 4. | CLI review |
| L-7 | Text output escapes control and most directional characters but not U+200E, U+200F, U+061C, zero-width characters or U+FEFF, so a record name can render misleadingly. No line forging is possible. From source reading. | CLI review |
| L-8 | The published `MemoryStoreApi` type still declares `createMemoryStore(): Store`, though the function now accepts `{ sourceWatermark }`. No runtime effect. | CLI review |
| L-9 | Name search covers current heads only. A name carried only by a superseded revision returns "not in this store"; it is reachable through `--history`. The README does not say so. | CLI review |

### Findings on the earlier candidate, and what became of them

An earlier candidate, `351c5de4f2144a3786ded594c7c554facaae0285`, was frozen, packaged and independently reviewed first (`freeze1-review/store`, `freeze1-review/cli`, and a pre-release requirements review, `discovery-preflight/requirements`). Those reviews found one High, two Medium and two Low. A repair wave followed, and the frozen commit above is its result. The final reviewers re-tested each one:

| Earlier finding | Status in the frozen commit |
|---|---|
| High: a writer opened before the v2 migration could append afterwards, leaving revisions out of the index and blocking later writes | **Resolved.** The store reviewer ran the real base build against the frozen one on PGlite and on live PostgreSQL 17.5; the old writer's append was refused and stored data was unchanged |
| Medium: case-insensitive matching only lowercased, so Σ did not match ς | **Resolved** for the requested cases; fold limits remain as L-5 |
| Medium: archive inspect had no size bound | **Partly closed.** A 256 MiB cap was added; the rest is M-3 |
| Low: a malformed port in `TESSERA_PG_URL` did not give exit 4 | **Closed for the URL.** Every malformed URL port form tested exits 4. Residuals: L-6, and `PGPORT` as M-2 |
| Low: deliberately damaged index rows looked sound | **Partly resolved.** Stale watermarks, wrong heads and missing outgoing links now fail; the rest is L-1 |

No test result, checksum or review of the earlier candidate is counted toward the frozen commit in this report.

## 9. Limits

- **Strict check.** Not green on any machine in this goal, base included (section 7). A run on a machine with ordinary Unix-socket support is needed to settle whether the frozen commit passes it.
- **Query plans.** Tests show that an index path exists for each lookup. They do not bind the PostgreSQL planner, and M-1 is a measured case where it chose otherwise.
- **Upgrade.** Stop every writer running older code before migrating to schema v2; afterwards the database refuses their appends. There is no downgrade path: base code refuses to reopen a v2 database. The migration backfill and a rebuild each run in one transaction under the writer lock, so their duration grows with history and writers wait.
- **Archive mode.** Each call validates and replays the whole export (M-3). Its `updatedAt` is the source ledger's last commit time; it can be `null`, can move backwards, and says nothing about when the export or the index was made.
- **PostgreSQL mode.** `inspect` never migrates, so it exits 5 on a database still at v1.
- **Cursors.** They hold no snapshot across calls.
- **Scope of testing.** One Linux x64 environment per worker, PostgreSQL 17.5 only. No load, failover or multi-host testing, and no production-scale latency figures. The 256 MiB cap was tested at one byte over, not with a valid export of that size.
- **One live review gap.** The CLI reviewer had no server, so the successful `--postgres` path was exercised live by the validation run (13 queries of every kind) and by the suite, not by that reviewer.
- **Not done.** None of the twelve open findings was repaired. Nothing was pushed to `khaed1/Tessera`. No hosted CI ran.

## 10. How the goal ran

Five episodes and 20 of 50 items, in eight batches. Each wave's merge on the trunk:

| Batch | Kind | Items | Result | Trunk commit |
|---|---|---:|---|---|
| `discovery-core` | code | 3 | memory adapter, reference extractor, CLI option parser | `f4a7831` |
| `base-tests` | research | 2 | baseline on the unmodified base: strict 1098/1099, live 49/49 | |
| `discovery-completion` | code | 4 | PostgreSQL adapter and migration, `inspect` executable, shared conformance, projection fix | `45cbaa0` |
| `discovery-release` | code | 1 | integration, first candidate `351c5de` and its package | `448eb17` |
| `discovery-preflight` | research | 1 | requirements review; found the five issues in section 8 | |
| `freeze1-review` | research | 2 | independent review of the first candidate | |
| `discovery-repair` | code | 3 | writer fence and read guards, case folding, port and archive bounds | `6e06930` |
| `discovery-final` | code | 4 | package, two independent reviews and validation of the frozen commit | `36ddf7f` |

The plane's source checker flagged `base-tests/offline`. I do not rely on it: the base figures in section 7 are from the validation and store-review runs of the final wave.
