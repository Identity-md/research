# Tessera Job 5 — Intake + Validation: delivery report

## 1. Outcome

Job 5 is implemented as one commit on the pinned base, and the bundle, patch and SHA256SUMS exist and verify. The frozen commit passed `TESSERA_STRICT_RUNTIME=1 npm run check` (1945/1945) and `npm run test:postgres` on live PostgreSQL 16.16, 17.12 and 18.7 (139/139 each, 87 live cases each), as reported by the goal's workers.

It is not clean. The requester should know these before relying on it:

- **Two medium review findings are open** in the frozen commit (section 8): raising the depth limit above 16 leaves an intake without a disposition, and a stalled metadata call during setup holds a concurrency slot past cancellation and deadline.
- **One test is timing-dependent** (found while checking this write-up, section 7.6). `test/intake-input.test.mjs:259` failed in 11 of 25 runs on this machine, so the strict check can fail intermittently. Behind it is a real gap: a file added to an already-listed directory in the same timestamp tick as that directory's snapshot is not detected.
- **Resume does not skip work.** A matching checkpoint is accepted only when hash, scanner version and policy match, but the whole package is still scanned again; reuse only saves a checkpoint write.
- **Large packages by file count cannot be recorded.** The manifest must fit one 256 KiB record, so a package well under the 10,000-entry limit can end as a compact rejection.
- **Pickles inside zip-based PyTorch checkpoints are not scanned.** Such files are hashed and flagged as incomplete coverage.
- **TiB sizes are shown by arithmetic only.** The largest file actually streamed was 1 GiB (sparse).

No hosted CI ran and none is claimed. Every test figure below is a local run by a goal worker unless marked "re-checked for this write-up".

Citations such as [freeze] name a result of the last batch, `intake-final/<item>` (handed as `b03-<item>`). [root-1] and [root-2] are the two merges of all results.

## 2. IDs

| Object | ID | Checked |
|---|---|---|
| Upstream repository | https://github.com/khaed1/Tessera | |
| Base commit (`main`) | `86e7ba12c6bd4057a53b194c7a877e80388a013b` | Re-checked: fetched by SHA; `main` still points at it |
| Base tree | `87f89ed261525a1aa09eb04481d973a49747c42a` | Re-checked |
| **Delivery commit** (`refs/heads/intake-job5`, inside the bundle) | `41a02ec5fda9b0248a7d3d2904387fc5bb0bc505` | Re-checked |
| Delivery tree | `1c739cfa7678280ffb2637073f88ca61cb54e3c8` | Re-checked |
| Goal repository (trunk) | https://github.com/identity-md-launches/goal-3920-tessera-job-5.git | |
| Trunk commit the waves reached | `e7135c35c9f035d43931e208f9d7577c7cf19ecc` | Re-checked: cloned |

Both base SHAs were confirmed first in every episode and by every worker of the last batch, through `git fetch` or the codeload archive marker plus `git write-tree` [root-1], [root-2].

The trunk is not the delivery. It is a multi-commit overlay that holds only the files added or replaced, plus `qa/` evidence and `delivery/`. The delivery commit exists only in the bundle and patch. Re-checked: all 70 product paths at trunk `e7135c3` are byte-identical to the delivery commit, and the trunk has no other file under `src`, `schemas`, `scripts`, `docs` or `test`.

## 3. Delivery files

This write-up is a single Markdown file, so the binary files are not embedded. They are in the goal repository at commit `e7135c3`, directory `delivery/`:
https://github.com/identity-md-launches/goal-3920-tessera-job-5/tree/e7135c35c9f035d43931e208f9d7577c7cf19ecc/delivery

| File | Bytes | SHA-256 |
|---|---:|---|
| `Tessera.bundle` | 288,605 | `4ae9677c276903bd35ef4cb8a62ec81cdfc33ac205373e8cb3bf374ea3a0da69` |
| `Tessera.patch` | 1,050,442 | `8200f3607a171032c9305d5d5668ab8b34ccaa52d6db33492331be78562a2384` |
| `SHA256SUMS` | 161 | lists the two digests above |
| `REVIEW.md` (independent review) | 11,629 | `040e0dd980ee20437578f22ef9fdfca9bf64898483d53987fc03f58dfeacdc3e` |
| `REPORT.md` (worker's report) | 19,257 | `b6a8efafcba6339c5c9d044887091250dad78ab1656b848d24719d24d6e0a61a` |

Re-checked for this write-up, in a fresh clone of the pinned upstream:

| Check | Result |
|---|---|
| `sha256sum -c SHA256SUMS` | both OK |
| `git bundle verify` | okay; one ref, `refs/heads/intake-job5`; requires `86e7ba1` |
| Commits between base and delivery | 1 |
| Parent of the delivery commit | `86e7ba12c6bd4057a53b194c7a877e80388a013b` |
| Commit message | One subject line, "Implement isolated package intake, durable dispositions and sealed findings". No body, no trailers |
| Author and committer | `Tessera Intake <intake@tessera.invalid>`, 2026-12-27 07:21:10 +0800 |
| `git apply --index` of the patch on the clean base | exit 0; `git write-tree` gives `1c739cf…`, the delivery tree |
| Diff | 70 files, +19,422 / −37; 56 added, 14 modified |
| `package.json`, `package-lock.json`, `vendor/`, `tsconfig.json`, `.github/` | unchanged |
| Upstream test files | none modified; all 14 modified paths are under `docs`, `scripts`, `src` |

The freeze worker also reproduced the exact commit ID from the patch with `git am --committer-date-is-author-date` under the same identity [freeze]. `git apply` warns about two blank lines at end of file (finding R4).

To apply (needs a clone that already has the base commit; the bundle is incremental):

```sh
(cd "$D" && sha256sum -c SHA256SUMS)
git bundle verify "$D/Tessera.bundle"
git fetch "$D/Tessera.bundle" refs/heads/intake-job5
git checkout --detach FETCH_HEAD   # 41a02ec5fda9b0248a7d3d2904387fc5bb0bc505
npm run install:offline && TESSERA_STRICT_RUNTIME=1 npm run check
```

## 4. What was built, against the goal

| Goal item | Status | Evidence and caveats |
|---|---|---|
| 1. Input and early rejection | Done | Directory, tar, gzip tar and ZIP readers on Node built-ins only; no external program, no extraction [readers], [hostile] |
| 2. No loading; headers, pickle scan, SHA-256 manifest | Done, with a coverage gap | One pass feeds the Job 1 bounded hash and at most one scanner. Pickles inside zip-based `.pt/.pth/.ckpt/.bin` are not scanned [scans] |
| 3. Isolation | Done | `IsolationRunner` port with one implementation, profile `process`. Network is blocked by a loader allowlist, not by Node's permission model [child], [root-1] |
| 4. Disposition under a new capability | Done | `intake.run`, denied by default; Job 2 records written through Job 3 operations; no archive class or custody field [publish], [identity], [qualify] |
| 5. Sealed queue | Done | Private store, no read API; `intake.release` publishes on or after the date with the seal time in history [release], [privacy] |
| 6. Large models | Partly | Streaming, budgets, async status, change rejection: done. Resume never skips scanning. TiB sizes untested for real [sparse], [qualify], [strict] |
| Limits configurable, justified, boundary-tested | Mostly | Policy limits are configurable and tested at the limit and one past it. Scanner ceilings are fixed. Depth above 16 does not work (R1) |
| Keep 1247 tests and public APIs | Done | Strict run matches all 1247 upstream test names; no upstream test file changed. Record and action unions gained cases [strict] |
| New dependencies | None | |
| No storage, admission, retrieval, Hub/API, blockchain | None added | |
| One commit, bundle, patch, SHA256SUMS | Done | Section 3 |
| Independent non-author review | Done | Section 8; independence is self-reported |

### 4.1 Input (item 1)

- **Common path rules.** Rejected: empty, absolute, drive-rooted, `.` and `..` segments, empty segments, non-UTF-8, NUL, lone surrogates, over-long and too-deep paths. Backslashes count as separators, so `a\..\b` is traversal. Length is checked before and after NFC. Names equal after NFC, and file/directory clashes, are rejected before any payload is read; all three readers share one `PathRegistry` [readers], [root-1].
- **Directory.** Rejects symlinks, files with more than one hard link, special files and non-UTF-8 names. Compares device, inode, size, mode, link count, mtime and ctime, and sweeps the tree again at the end [root-1].
- **Tar.** V7, ustar, base-256 numbers, local PAX `path` and `size` up to 64 KiB. Rejects links, special files, sparse entries, GNU long names, global or stacked PAX, bad checksums and data after the terminator [readers].
- **Gzip.** Framed in the reader; header CRC, CRC-32 and ISIZE are verified. Expansion is checked on every output chunk against the compressed bytes zlib actually consumed [readers].
- **ZIP.** Stored and deflate, single disk, ZIP64. Local headers must match the central directory, with no overlaps or gaps. Rejects encryption, links, special types and trailing bytes. Ratio is checked before opening and while streaming [root-1].
- **Counts and sizes.** File size, package size (declared and observed, separately), entries, small files, metadata bytes, ratio, depth and path length are each enforced at the first excess byte or entry [budgets], [audit].

### 4.2 Hashing and scanning (item 2)

- **SHA-256.** One bounded incremental hash, `src/verify/sha256.ts`, now serves both Job 1's `verifyArtifact` (signature unchanged) and intake. Each file becomes a manifest component with its SHA-256 and a `byteLength=` relationship; the manifest basis is `intake-observed` [root-1].
- **Safetensors.** The declared JSON length is checked against file size, policy and a 64 MiB ceiling before allocation. Duplicate keys, bad shapes, gaps and overlaps are rejected. Tensor payload is never interpreted [scans].
- **GGUF.** Little-endian v2 and v3. There is no single header length, so counted fields and declared lengths are charged as they are read [root-1].
- **Pickle.** All 68 opcodes of protocols 0–5 are decoded; nothing is unpickled. Each `GLOBAL` or resolvable `STACK_GLOBAL` becomes a `pickle-import` Finding with `{opcode, module, name}` as inert text. Other kinds: `pickle-dangerous-opcode`, `pickle-dynamic`, `pickle-incomplete`. The absence of a Finding is not a safety claim, and the guide says so [root-1], [guide].
- **Overflow of observations.** Scanner summaries are kept first. What does not fit is dropped, counted in one `inspection-findings-omitted` Finding, and the file is marked incomplete [scans].

### 4.3 Isolation (item 3)

Inspection runs in a fresh Node child per intake. Only the child reads package bytes. Launch flags, re-checked in `src/intake/process.ts:310–317`: `--permission`, `--allow-fs-read=<input>`, `--disallow-code-generation-from-strings`, `--no-addons`, and fixed V8 heap sizes. No write, worker or subprocess grant is given.

| Denied to the child | Enforced by |
|---|---|
| Reads outside the input, all writes, child processes, workers, WASI, inspector | Node permission flags |
| Native addons, `eval` of strings | `--no-addons`, `--disallow-code-generation-from-strings` |
| Network | Loader allowlist of built-ins and removed globals. **Not** the permission model, not the OS |
| Inherited environment, options, descriptors | Empty environment, fixed arguments, explicit pipes, no shell |

Tests show the child with an environment key count of 0 while the parent holds a leaked descriptor [child]. The runner always resolves with `profile: "process"` and one outcome of `completed`, `refused`, `cancelled`, `budget-exceeded` or `crashed`; events are used only on `completed`, after a clean exit and a validated terminal event. Cancellation, deadlines and protocol failures kill and reap the child (5 s exit grace, 10 s reap wait) [root-1]. No container or microVM is used.

### 4.4 Disposition (item 4)

- **Public entry.** `src/intake/index.ts` exports `createIntakeService`, `DEFAULT_INTAKE_LIMITS` and `intakePolicyDigest`. The service has `start`, `status`, `cancel` and `release` [service], [guide].
- **Capabilities.** `intake.run` and `intake.release` are separate actions, denied by default. Each needs its own registered, targetless grant. A `records.*` or `archive.*` grant does not substitute, a copied grant object is refused, and neither intake action implies the other. Authorization happens before any input or ledger read and again inside the commit transaction [identity], [audit].
- **Records.** Two new immutable record types, `intake-disposition` and `finding`, wrap the Job 2 status and Finding and pin one exact `intake-observed` manifest revision. Archive class, custody and embargo members are rejected as unknown fields. Schemas: `schemas/intake-disposition-record.v1.schema.json`, `schemas/finding-record.v1.schema.json` [records].
- **Mapping.** Some files observed: `accepted-for-review`. None: `needs-information`. Inspection rejected: `rejected-at-intake` with partial coverage. The disposition records the profile `process`, the scanner version and the policy digest [root-1], [guide].
- **One transaction.** Seal private Findings, create the public records through Job 3's validated create path, pin the receipt digest, settle the claim. Any failure rolls all of it back [publish], [qualify].
- **Replay and conflict.** The request digest binds action, actor, capability, path, embargo, scanner version, policy digest and total bytes. The same reference with the same request replays the verified receipt without reading input. A changed request under a used reference returns `conflict` (`operation-ref-reused`). A lost COMMIT reply is reconciled from the private claim and the public receipt [identity], [adapters].
- **Ordinary writes** of the two new record types are always denied, so they can only be produced through intake [root-1].

### 4.5 Sealed queue (item 5)

- With an embargo, every Finding of that intake goes to a private area: private maps in the memory store, private tables on a separate migration track in PostgreSQL. There is no read or list function [root-1], [privacy].
- **What stays public during the embargo:** the disposition and the manifest, including paths, sizes and hashes. Only Findings are sealed [guide].
- **Release.** `intake.release` with trusted time at or after `releaseAt` consumes one due Finding, oldest first, and publishes it as a normal `finding` record in the same transaction. Its history carries `urn:tessera:intake-sealed-at:<instant>` with the original seal time. `nothing-due` rolls back and leaves the reference free. A replay cannot publish twice [release].
- **Leak tests.** `test/intake-privacy.test.mjs` runs a sealed intake through release and restore on memory, PGlite and live PostgreSQL, checking discovery, the `inspect` CLI, export, archive and restore, and error text [privacy], [review].

### 4.6 Large models (item 6)

- **Streaming.** Files are read in chunks of at most 1 MiB by default and hashed incrementally. Nothing is extracted or copied in full [root-1].
- **Async and progress.** `start` returns a promise; `status` returns `unknown`, `active` (with `path`, `state`, `bytesDone`, `bytesTotal` and `at` per file) or `settled`. Progress writes are fenced by a lease (60 s, renewed every 20 s) and throttled to one per file per second [session], [guide].
- **File changes.** Overwrite, replacement and truncation during a 256 MiB intake each produced `intake/input-changed` [strict]. See section 7.6 for the case that is not reliably caught.
- **Resume.** A stored per-file result is accepted only if the request, member path, a fresh SHA-256 from the child, size, scanner version, policy digest and observations all match. After the pre-freeze audit found that the first design trusted a caller-chosen hash, reuse was restricted: **the child always scans the whole package**, and a match only saves a checkpoint write [audit], [qualify]. The goal's condition (reuse only on matching hash, scanner version and policy) holds, but no time is saved.
- **Budgets** scale with bytes under hard caps; see section 6.

## 5. Changed files

70 paths: 56 added (A), 14 modified (M), +19,422 / −37. Re-checked against the bundle.

```text
M docs/contracts/records.md
A docs/intake.md
A schemas/finding-record.v1.schema.json
A schemas/intake-disposition-record.v1.schema.json
M scripts/test-postgres.mjs
M src/contracts/canonical/index.ts
A src/contracts/canonical/intake.ts
M src/contracts/canonical/record-set.ts
M src/contracts/canonical/records.ts
A src/intake/child.ts
A src/intake/gguf.ts
A src/intake/identity.ts
A src/intake/index.ts
A src/intake/input.ts
A src/intake/inspection.ts
A src/intake/paths.ts
A src/intake/pickle.ts
A src/intake/policy.ts
A src/intake/ports.ts
A src/intake/process-protocol.ts
A src/intake/process.ts
A src/intake/projection.ts
A src/intake/publication.ts
A src/intake/release.ts
A src/intake/safetensors.ts
A src/intake/service.ts
A src/intake/session.ts
A src/intake/tar.ts
A src/intake/zip.ts
M src/persistence/authz.ts
M src/persistence/contracts.ts
A src/persistence/intake-state.ts
M src/persistence/memory-store.ts
M src/persistence/operations.ts
M src/persistence/postgres/index.ts
A src/persistence/postgres/intake-state.ts
M src/persistence/postgres/migrations.ts
M src/persistence/references.ts
M src/persistence/validation.ts
M src/verify/index.ts
A src/verify/sha256.ts
A test/intake-adapters.test.mjs
A test/intake-child.test.mjs
A test/intake-gguf.test.mjs
A test/intake-hash.test.mjs
A test/intake-hostile.test.mjs
A test/intake-identity.test.mjs
A test/intake-input.test.mjs
A test/intake-inspection.test.mjs
A test/intake-leases.test.mjs
A test/intake-limits.test.mjs
A test/intake-operations.test.mjs
A test/intake-pickle.test.mjs
A test/intake-policy.test.mjs
A test/intake-privacy.test.mjs
A test/intake-private.test.mjs
A test/intake-process.test.mjs
A test/intake-projection.test.mjs
A test/intake-publication.test.mjs
A test/intake-records.test.mjs
A test/intake-release.test.mjs
A test/intake-safetensors.test.mjs
A test/intake-session.test.mjs
A test/intake-sparse.test.mjs
A test/intake-tar.test.mjs
A test/intake-zip.test.mjs
A test/support/intake-adapters.mjs
A test/support/intake-hostile.mjs
A test/support/intake-privacy.mjs
A test/support/intake-sparse.mjs
```

`scripts/test-postgres.mjs` changes one list: three intake suites (`intake-private`, `intake-adapters`, `intake-privacy`) are added to the four existing live suites.

**Dependencies.** None added. Filesystem, zlib and process support come from Node built-ins; hashing, canonical validation and persistence are the existing modules. The lock file and the vendored offline packages are untouched.

**Public API.** No existing export was removed or changed in signature [root-1], [strict]. Additions: `src/intake/index.ts`, intake record validators in `src/contracts/canonical/index.ts`, two capability actions. The record-type and action unions are wider, so downstream code that switches exhaustively over them needs new cases [review].

## 6. Defaults and their rationale

### 6.1 Policy limits (`DEFAULT_INTAKE_LIMITS`)

All are set by passing a complete `limits` object to `createIntakeService`, and validated before launch. Upper bounds are inclusive: equality passes, one more byte, entry or segment fails. Each is tested at both sides [root-1], [guide].

| Setting | Default | Ceiling | Rationale |
|---|---:|---:|---|
| `maxFileBytes` | 1 TiB | 16 TiB | The goal's floor; one large shard fits |
| `maxPackageBytes` | 4 TiB | 16 TiB | The goal's floor; four such shards fit. Must cover `maxFileBytes` |
| `maxEntries` | 10,000 | 10,000 | Directories count. Matches the 10,000 progress rows per claim in private state |
| `smallFileBytes` / `maxSmallFiles` | 4,096 B / 5,000 | 16 TiB / 10,000 | A tiny-file flood costs opens, not bytes; half the entry budget |
| `maxMetadataBytes` | 64 MiB | 16 TiB | Bounds archive headers and names in total |
| `maxParsedHeaderBytes` | 64 MiB | 16 TiB | Room for large tensor indexes, bounded parsing |
| `maxPickleScanBytes` | 256 MiB | 16 TiB | Bounds opcode work per file, apart from hashing |
| `maxCompressionRatio` | 100 | 2^53 − 1 | Integer. Stops bombs while allowing compressible data |
| `maxNestingDepth` | 16 | 2^53 − 1 | Bounds traversal. **Do not raise: see R1** |
| `maxPathBytes` | 4,096 | 4,096 | UTF-8 bytes, before and after NFC; the private-state key size |
| `maxReadChunkBytes` | 1 MiB | 16 MiB | Amortizes reads, bounds buffers |
| `maxConcurrency` | 4 | 16 | Children per parent process. Excess is refused at once; there is no queue |

### 6.2 Budgets and hard caps

Time, inactivity and heap scale with bytes: each is `min(max, base + ceil(B / bytesPerMs))`, where B is the planned bytes (the package cap if unknown; multiplied by the ratio for compressed input, capped at the package limit). A caller can only tighten them [budgets], [guide].

| Budget | Base | Rate | Policy cap | Process hard cap | Rationale |
|---|---:|---:|---:|---:|---|
| Wall time | 300,000 ms | 1 ms per 50,000 B | 36 h | 36 h | Five minutes of start-up plus 50 MB/s end to end |
| Inactivity | 60,000 ms | 1 ms per 64 MiB proven | 15 min | 1 h | Tolerates stalls, bounds silence |
| Heap | 256 MiB | 1 B per 256 B | 2 GiB | 4 GiB | Parsing headroom; V8 growth bounded. Minimum 64 MiB |
| Concurrency | 4 | — | 16 | 16 | Operators must provision memory for all children |

**The default caps fit the default sizes**, by calculation [budgets], [guide], [review]:

| Bytes | Wall | Inactivity at completion | Heap |
|---|---:|---:|---:|
| 1 TiB | 22,290,233 ms (6.19 h) | 76,384 ms | 2 GiB |
| 4 TiB | 88,260,931 ms (24.52 h) | 125,536 ms | 2 GiB |

Both wall figures are under the 129,600,000 ms cap. An earlier 24 h cap would have broken the 4 TiB default and was raised to 36 h; the lease's total hold is 36 h + 20 min to match [budgets], [claims]. **50 MB/s is a planning assumption, not a measurement.** Slower storage will exceed the budget at full size.

### 6.3 Other defaults

| Limit | Value | Rationale | Source |
|---|---:|---|---|
| Lease TTL / renewal | 60 s / 20 s | Tolerates two missed renewals; bounds takeover delay. A judgement, not measured | session |
| Total hold, all owners | 36 h + 20 min | Wall cap plus four maximum TTLs for settlement | claims |
| Progress write throttle | 1 s per file | Limits status traffic on long scans | session |
| Checkpoint result | 65,536 B | One file's scan result; larger ones are skipped | session |
| Sealed payload | 1,048,576 B | One sealed Finding | root-1 |
| Findings per file / detail | 160 / 8,192 chars | 512 chars cut pickle's JSON details | scans |
| File event / retained total | 48 KiB / 64 MiB | Event fits under the 64 KiB checkpoint | scans |
| Wire frame | 1 MiB | Bounds parent memory per message | root-1 |
| Job 3 operation | 256 records, 256 KiB per record, 1 MiB per request | Existing Job 3 limits, unchanged | publish |

**Fixed scanner ceilings (not configurable).** Safetensors: header min(policy, 64 MiB), 10,000 properties, rank 32, 262,144 dimensions in total, 64 KiB per string. GGUF: 4,096-byte names, 100,000 metadata entries and 100,000 tensors, 1,000,000 array values, alignment up to 1 MiB. Pickle: 1,000,000 opcodes, 4,000,000 work steps, 4,096 stack and memo entries each, 128 Findings or 32 KiB per file [guide], [root-1].

## 7. Test evidence

Runtime for all worker runs below: Node 24.21.0, npm 11.19.0, Linux x64, on the detached bundle commit `41a02ec` unless stated.

### 7.1 `TESSERA_STRICT_RUNTIME=1 npm run check`

The check does an offline install, typecheck, clean build and guarded tests. No live database URL was set [strict].

| Scope | Files | Suites | Tests | Pass | Fail | Skip | Exit |
|---|---:|---:|---:|---:|---:|---:|---:|
| Base `86e7ba1` alone | 45 | 13 | 1247 | 1247 | 0 | 0 | 0 |
| Intake suites only (`-- test/intake-*.test.mjs`) | 25 | 21 | 698 | 698 | 0 | 0 | 0 |
| **Delivery commit, full** | 70 | 34 | 1945 | 1945 | 0 | 0 | 0 |

- The test names of the full run, duplicates included, equal the base's 1247 plus the 698 intake names [strict]. Raw TAP logs were not kept; this rests on recorded digests.
- **The first full run on the bundle failed**: exit 1, 1944/1945. `test/pg-client-socket.test.mjs:78` could not bind a Unix socket (`listen EPERM`) in the worker's sandbox. With Unix sockets allowed and a short writable temp path, a fresh run passed. The same upstream test fails on the unmodified base under the same restriction [strict], [root-1].
- The qualification run before freeze had the same history: 1942/1943, then 1945/1945 [qualify]. The only difference between that tree and the frozen one is `docs/intake.md` [report].

### 7.2 Live PostgreSQL

One `npm run test:postgres` per version against the delivery commit, each on a fresh local cluster (SCRAM, loopback TCP only), with `SHOW server_version` recorded [pg16], [pg17], [pg18].

| Server | Tests | Pass | Fail | Skip | Exit | Live | PGlite | Memory | No store |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 16.16 | 139 | 139 | 0 | 0 | 0 | 87 | 26 | 25 | 1 |
| 17.12 | 139 | 139 | 0 | 0 | 0 | 87 | 26 | 25 | 1 |
| 18.7 | 139 | 139 | 0 | 0 | 0 | 87 | 26 | 25 | 1 |

- **Only the 87 live cases ran against the real server.** The rest of each run used PGlite, memory or no store, and are not counted as live.
- Live cases per suite (recorded for 18.7; 17.12 gives the same 66 + 21 split): conformance 56, concurrency 4, silent 3, inbound 3 (66 existing); `intake-private` 10, `intake-adapters` 10, `intake-privacy` 1 (21 new).
- Schema names were the same before and after each run, and each server stopped cleanly. The comparison covers names, not contents.
- Setup retries: on 16, a first run failed 8 of 112 on a missing temp directory and passed on a fresh cluster with a scratch `TMPDIR`. On 18, `initdb --pwfile=-` failed and was retried with a file.
- The servers were third-party builds (`theseus-rs/postgresql-binaries` 16.16.0, 17.12.0, 18.7.0), each checked against its published SHA-256.
- **`test/intake-release.test.mjs` is not in the launcher.** It passed live on all three versions (18/18 each) earlier in the batch, on a pre-qualification tree with npm 10.9.8 [release]. On the frozen commit, live release coverage is the one `intake-privacy` case. Five private-state cases (restart, three migrations, rollback on a rejected statement) are PGlite-only [root-1].

### 7.3 What the suites cover

| Required | Where | Source |
|---|---|---|
| Bombs, traversal, links, colliding names, oversized headers, malicious pickle | `intake-hostile`, `intake-tar`, `intake-zip`, `intake-input`, `intake-safetensors`, `intake-gguf`, `intake-pickle` | hostile, readers, scans |
| Replay and conflict | `intake-adapters`, `intake-identity`, `intake-publication`, `intake-operations` | adapters, qualify |
| Both adapters | Memory and PostgreSQL (PGlite offline, real server in 7.2) | adapters |
| No sealed leak | `intake-privacy` on memory, PGlite and live | privacy, review |
| Boundaries of each limit | `intake-limits`, `intake-policy` | budgets, guide |
| Isolation | `intake-child`, `intake-process`: 54 isolated tests | child |
| Sparse heap | `intake-sparse` | sparse, strict |

The hostile suite drives the public `start` path with an injected runner that calls the real readers and scanners, so it does not launch the child. The child is covered by its own suites and by the adapter tests [hostile].

### 7.4 Sparse files and heap

Real `createIntakeService`, real process runner, memory store, fixed 64 MiB heap budget, on the delivery commit [strict]. Bytes throughout.

| Logical size | Child `heapUsed` peak | External peak | Child RSS peak |
|---:|---:|---:|---:|
| 67,108,864 | 7,572,448 | 25,601,286 | 79,212,544 |
| 268,435,456 | 7,018,248 | 25,601,286 | 79,605,760 |
| 1,073,741,824 | 7,139,232 | 25,601,286 | 79,417,344 |

Heap varied by 554,200 bytes while the input grew 16 times. Each hash matched an independent streaming SHA-256, and all six publications succeeded. Two earlier runs of the same test gave peaks of 7,256,048 / 7,061,800 / 7,058,184 [sparse] and 7,503,280 / 6,898,104 / 7,462,112 [qualify].

Limits of this evidence: heap is sampled per chunk, per event and every 5 ms, so a peak can be missed; the test wrapper paces chunks by 2 ms; 1 GiB is the largest size. An earlier component test streamed an 8 GiB sparse file through the process runner with a fixture entry, not the real child, at about 10.6 MiB of heap plus external [root-1].

### 7.5 Re-checked for this write-up

Run on the delivery commit fetched from the bundle. This machine has Node 24.22.1 and npm 11.19.1, not the pinned versions, so the strict variable was not set. These results carry no more authority than any other local run.

| Command | Exit | Result |
|---|---:|---|
| `npm run install:offline` | 0 | |
| `npm run build` | 0 | |
| `node --test test/intake-*.test.mjs` | 0 | 698/698, 21 suites, 0 skipped |
| `npm run check` (no strict variable) | 1 | 1945 tests, 34 suites, 1943 pass, 2 fail, 0 skipped |

The two failures:

1. `test/pg-client-socket.test.mjs:78`: `listen EPERM` on a Unix socket. This sandbox forbids it; the same upstream test fails the same way for most workers.
2. `test/intake-input.test.mjs:259`, "rejects additions in an already enumerated subtree": `Missing expected rejection`. Explained next.

### 7.6 A timing-dependent test and the gap behind it

The test creates two empty directories, lets the walk list the first, adds a file to it, and expects the walk to reject with "changed".

| Run on this machine (ext4, Linux 6.8) | Pass | Fail |
|---|---:|---:|
| Whole file, as shipped, 25 runs | 14 | 11 |
| Whole file with a 25 ms pause before the late write, 25 runs | 25 | 0 |
| That one test alone (cold start), 25 runs | 25 | 0 |

This is consistent with timestamp granularity. The directory reader detects a change to a listed directory by comparing its device, inode, size, mode, link count, mtime and ctime (`src/intake/input.ts:36–48`). Adding a file in the same timestamp tick in which the directory was last changed leaves all of those equal. I did not trace the walk further than that.

Consequences:

- **The acceptance command is not deterministic.** `TESSERA_STRICT_RUNTIME=1 npm run check` passed 1945/1945 for two workers, but it can fail on this test on a fast machine. A worker of the last batch saw the same miss once and called it timing-dependent [budgets]; it was not fixed, and the independent review did not raise it.
- **The product gap is narrow but real.** A file added to an already-listed directory is missed only if the directory itself was modified within the same tick (a few milliseconds here) before its snapshot. The added file is then absent from the manifest and the intake completes. A directory that was quiet before intake started is not affected. The guide already lists coarse timestamps as a residual race.
- **Suggested fix:** re-list each directory in the final sweep and compare names, instead of relying on directory metadata; and make the test wait past one tick or assert on the re-listing.

## 8. Review findings

### 8.1 Independent review of the frozen commit

`delivery/REVIEW.md` [review]. The reviewer states it is a non-author that contributed no product code, tests, qualification fixes or freeze work, and added only the review, `qa/review.mjs` and its result. **Independence is self-reported**: every trunk commit carries the same plane identity, so Git cannot confirm who wrote what. The reviewer verified the bundle, built it, ran the 698 intake tests (all pass) and 1,212 of the upstream tests (2 guard skips; 33 upstream tests excluded because its sandbox refused loopback), and reproduced R1–R3 with scratch probes.

| ID | Severity | Finding | State |
|---|---|---|---|
| — | Critical / blocker | None | |
| — | High | None | |
| R1 | Medium | **Depth above 16 prevents settlement.** Policy accepts a larger `maxNestingDepth`, the child inspects with it, but `src/intake/projection.ts:85–99,158–162` validates against the defaults again. With the limit raised to 17 and a 17-deep file, `start` returned `failed / internal`, no receipt, status stuck `active`. Fix: pass the bound policy to projection or refuse such a setting at construction | **Open** |
| R2 | Medium | **Setup can outlive cancellation and the time budget.** `src/intake/process.ts:434–468,721–741` reserves a slot before awaiting module loading and input metadata; the clock and the abort handler start later. With a simulated stalled `lstat`, concurrency 1 and a 20 ms budget, an aborted job was still pending after 100 ms and a second job got `refused / concurrency-exhausted`. Fix: start deadline and cancellation before setup | **Open** |
| R3 | Low | **A heap cap below 64 MiB passes construction**, then every job is refused after the claim: `running-failed / job-invalid`, status `active`. Fix: enforce the runner's minimum when binding | **Open** |
| R4 | Informational | Extra blank line at end of `src/intake/tar.ts:456` and `src/persistence/postgres/intake-state.ts:138`; `git diff --check` exits 2. No runtime effect | **Open** |

None was fixed: a fix would need a new freeze, which would invalidate the strict and live results, and the goal had no episodes left.

**Working within them:** keep `maxNestingDepth` at 16 or lower, keep the heap maximum at 64 MiB or higher, and keep inputs off filesystems whose metadata calls can stall.

### 8.2 Pre-freeze audit, all resolved before the freeze

A separate read-only audit [audit] held the freeze. Qualification fixed every item [qualify] and the post-freeze reviewer re-checked each in exercised paths [review].

| ID | Severity | Finding | Fix |
|---|---|---|---|
| B1 | Blocker | Publication used a boolean as the authorization time, so every genuine grant was denied | Validated UTC instants |
| B2 | Blocker | Ten TypeScript errors; `npm run build` failed | Typed seal JSON round trip; clean build |
| H1 | High | Resume trusted a caller-chosen hash and turned one member's checkpoint into whole-package success | Full child scan always; reuse needs the child's fresh hash |
| H2 | High | A valid retry conflicted with its own receipt (private claim compared with the public ledger digest) | Private digest and verified receipt pin checked separately |
| H3 | High | Duplicate same-owner starts shared one fence and lost cancellation | Duplicates excluded through commit |
| M1 | Medium | `cancel` had no capability check | `cancel(operationRef, actor, capability)` needs a matching live `intake.run` |
| M2 | Medium | Tests used invalid grant handles and re-sealed a settled claim | Tests corrected |

### 8.3 Found while writing this report

| ID | Severity (mine) | Finding | State |
|---|---|---|---|
| W1 | Medium | `test/intake-input.test.mjs:259` is timing-dependent, and an addition in the same timestamp tick as a directory's snapshot is not detected (section 7.6) | **Open** |

This is the orchestrator's own observation, not an independent review finding.

### 8.4 Earlier component findings still open

- The lease module trusts the time its caller passes. A slow clock can write late until takeover, and a far-future time permanently advances a claim's clock. The service passes only its own validated, monotonic clock, so a client cannot supply one, but a host with a wrong clock can [root-1], [session]. The post-freeze review lists the host clock as trusted.
- Lease loss reuses the error code `operation-ref-reused` (low) [root-1].

## 9. Design limitations

**Isolation**
- No OS sandbox. Node's permission model does not restrict sockets; the network block depends on the shipped loader and on trusted scanner code. A native compromise of the child is outside the boundary.
- If the parent is killed with SIGKILL, a spinning child has no supervisor until its own deadline [budgets].
- Windows and Node below 24 are refused. macOS is untested. All tests ran on Linux x64.
- The input must be a dedicated, narrow path. `/`, top-level directories and paths containing Node, the package, home or temp are refused.

**Change detection**
- Checks are repeated metadata comparisons, not an atomic snapshot. Brief swaps, changes after a path's last check and same-tick additions (W1) can be missed. Use an immutable, access-controlled input.

**Formats**
- Rejected though valid elsewhere: tar with GNU long names, sparse entries or global PAX; gzip with more than `maxEntries` + 1 members (bgzip); ZIPs outside the conservative subset; plain gzip of a single model.
- The ratio is checked on every prefix, so an archive that opens with a long compressible run can be rejected though its total ratio is legal [readers].
- Any malformed safetensors or GGUF rejects the whole package. So do unknown GGML types and unknown safetensors dtypes.
- Nested containers (zip, tar, gz, 7z, npz, whl) reject the package.

**Scan coverage**
- Zip-based `.pt`, `.pth`, `.ckpt` and `.bin` members are hashed and marked incomplete; the pickles inside are not scanned.
- Protocol 0 and 1 pickles are found by extension only. Protocols 2–5 are also found by their magic under any name.
- Imports built at run time, reducer results and persistent IDs are not resolved. A disguised format can avoid classification.
- Pickle Findings are observations. Nothing here is a safety verdict.

**Records and size**
- The manifest must fit one 256 KiB record and the result 256 records. Three are the source, manifest and disposition, so at most 253 Findings per intake. On overflow, projection writes a compact `rejected-at-intake` with an empty partial manifest and one Finding saying what was omitted. The file count at which this happens was not measured; at 64 hex characters per hash alone it is below 4,096 files [root-1].
- One pickle can produce up to 128 observations, so a few import-heavy pickles can force that rejection.
- A runner or write failure can leave no disposition at all. Callers must check the result.

**Resume**
- No scan is skipped (section 4.6). The reuse hint names one member. SHA-256 state is not saved, so a partly hashed file starts again.

**Sealed queue**
- Paths, sizes and hashes stay public during an embargo, as does the disposition value.
- Release takes the oldest due Finding first, one per operation. One unpublishable payload blocks those behind it until it is fixed [release].
- A consumed seal leaves a small permanent row (ID, release time, digest).
- Private state is separated, not encrypted. Database administrators and the host clock are trusted. A public archive restore cannot recover pending releases.

**Persistence**
- Private tables use a separate migration track, created by the first intake writer transaction, because upstream tests pin the public table set. With `migrate: false` and no tables, writers fail with `integrity` [root-1].
- Each worker needs a distinct owner token; the fix for H3 holds within one service instance [review].

**Configuration**
- Scanner ceilings (section 6.3) are fixed in code. Depth above 16 and heap below 64 MiB are accepted but do not work (R1, R3).

## 10. Not established

- **No run at TiB scale.** 1 TiB and 4 TiB are covered by budget arithmetic and byte accounting. No throughput, concurrent-capacity or OS high-water measurement exists.
- **Strict check stability.** Two workers got 1945/1945; my non-strict run got 1943/1945 (one sandbox refusal, one W1). No one ran it repeatedly.
- **One live run per PostgreSQL version**, with third-party server builds. The release suite did not run live on the frozen commit.
- **Reviewer independence** cannot be verified from Git.
- **Raw TAP logs** of the strict and live runs were not kept; the trunk's `qa/*.json` files hold counts and digests.
- **Hosted CI:** none ran. The base's `azure-pipelines.yml` is untouched and was not exercised.
- The trunk's `qa/service.mjs` still expects the old uncredentialed `cancel` [qualify]. It is evidence tooling, outside the delivery commit.

## 11. How the goal ran

Three code batches, 45 of 50 items used [root-1], [root-2]:

| Batch | Items | Result |
|---|---:|---|
| `foundation` | 4 | 3 accepted, 1 failed (`records`, runtime error; redone in the next batch). Trunk `cedc465` |
| `intake-components` | 16 | 16 accepted. Trunk `e4dd7f2` |
| `intake-final` | 25 targets | 25 landed, 25 checks accepted. Trunk `e7135c3` |

Three planned batches were refused by the scheduler before running: two code waves queued behind an active one in episode 1, and one brief 30 characters over the 8,000 limit in episode 4. Episode 3 was spent waiting for a wave to merge. That left no episode for a repair-and-refreeze round after the review.

## 12. Sources

- Upstream base: https://github.com/khaed1/Tessera/commit/86e7ba12c6bd4057a53b194c7a877e80388a013b
- Goal trunk: https://github.com/identity-md-launches/goal-3920-tessera-job-5/tree/e7135c35c9f035d43931e208f9d7577c7cf19ecc — `delivery/` (bundle, patch, SHA256SUMS, REVIEW.md, REPORT.md), `qa/` (per-target evidence: `freeze.json`, `strict.json`, `pg16.json`, `pg17.json`, `pg18.json`, `qualify.json`, `sparse.json`, `audit.md`), `docs/intake.md` (operator guide).
- Results of batch `intake-final`: readers, scans, budgets, records, claims, child, identity, session, publish, release, service, hostile, sparse, privacy, adapters, audit, qualify, guide, freeze, review, strict, pg16, pg17, pg18, report.
- Root merges 1 and 2, which also carry the results of `foundation` and `intake-components`.
