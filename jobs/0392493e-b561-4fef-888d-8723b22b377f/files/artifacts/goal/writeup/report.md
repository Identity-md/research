# Tessera Job 6.1 — Finish Archive Admission: report

## 1. Result: the goal is not met. There is no release.

The goal says "Done means a release, not green tests". No release exists.

- The goal produced one frozen **candidate**: commit `543666c34617e77e80f4edbb598c2b8c3706871d`, tree `0cf85c386d122a898e7d742ce9324fd3b07abb8e`, sole parent `041155b02966ef9fd45548c729a893211d680340`. It rebuilds from the attached bundle and from the attached patch, its tests are green, and it ran on PostgreSQL 16, 17 and 18.
- **It must not be merged.** Both independent reviews of that exact commit say hold. Nine defects are open, seven high and two medium (D1–D9, section 4). I re-ran all nine in this revision and all nine reproduce.
- No commit repairs any of them. The goal's five episodes are spent, and the goal repository has not moved since the candidate's evidence landed.
- All six goal items and the release requirement are therefore **not met** (section 3).

What the requester receives is an accurate statement of where the work stands, a candidate that can be rebuilt and inspected, and a bounded repair list (section 8). What the requester does not receive is a commit to merge or a review that clears one. Closing the goal needs a further repair round, a new freeze and a new non-author review; a report cannot substitute for them.

No hosted CI was run and none is claimed. Every figure below comes from a local run.

**How statements are tagged**

- **[run]** I ran it for this revision, on the candidate rebuilt from the attached bundle, with Node 24.21.0 and npm 11.19.0 and the vendored dependencies (`npm run install:offline`, `npm run build`, both exit 0).
- **[att: file]** stated in a file attached on the goal repository at the pinned commit (section 2), which anyone can open.
- **[wr: name]** stated only in a worker result handed to this write-up and not attached anywhere; its SHA-256 is in section 9. Nothing in sections 1, 3 or 4 depends on a [wr] statement.

## 2. Pins, repository and attachments

| What | Value | Tag |
|---|---|---|
| Base, khaed1/Tessera `main` | commit `041155b02966ef9fd45548c729a893211d680340`, tree `35bcdf9966b84b0db7e899870f8592387299f377`, 490 files; `main` still points there | [run] |
| Job 6 partial work | identity-md-launches/goal-3943-tessera-job-6 @ `3a046f3e94b17fdabca11180d2457cbc52837a8b`, own tree `fb569a97f82672c5e62fde54b9aedd2c3f29db1c` | [att: delivery/offline.json] |
| Base plus Job 6 `src/`, `schemas/`, `test/` | tree `8a55a16a0813266f0831651023d6a5e122908c4a` (24 files laid over the base, 505 files) | [att: delivery/offline.json, both reviews]; I confirmed it myself in episodes 1–3, not again now |
| Goal repository (trunk) | https://github.com/identity-md-launches/goal-3964-tessera-job-6-1 at `e5866f22e1c79b28fdff208d5089a92555eb2f04`, tree `74b4b69383176d74057f7427df1de95d47e2bc16`, 95 files; the only ref is `main` | [run] |
| Candidate | commit `543666c34617e77e80f4edbb598c2b8c3706871d`, tree `0cf85c386d122a898e7d742ce9324fd3b07abb8e`, ref `refs/heads/tessera-job-6.1-frozen` | [run] |

The trunk's own commits are transport for the goal's waves. They are not the product commit and do not have the upstream parent. The product commit exists only inside the bundle and as the patch.

**The candidate commit [run].** One commit above the base, one parent (`041155b…`), message `Finish Archive Admission`, empty body, `git interpret-trailers --parse` prints nothing. Against the base: 76 files, +13,115 −108. 58 added (42 under `test/`, 15 under `src/`, 1 under `schemas/`) and 18 modified (17 under `src/`, plus `scripts/test-postgres.mjs`). No existing test file is modified.

**Attachments [run].** Sizes and SHA-256 of the files at trunk commit `e5866f22`. Each is at `https://github.com/identity-md-launches/goal-3964-tessera-job-6-1/blob/e5866f22e1c79b28fdff208d5089a92555eb2f04/<path>`.

| Path | Bytes | SHA-256 |
|---|---|---|
| delivery/tessera-job-6.1.bundle | 201,925 | `3ee8697da62a022aad484da4ca2cf5fe4863b70ec0b2770bd25e5dfa9e7a6a6e` |
| delivery/tessera-job-6.1.patch | 778,921 | `bc23673751f024d9db415b24245e5747962da05b30e62e3f42f27a58dcf111ee` |
| delivery/SHA256SUMS | 365 | `1ee0b88bb012d4d655eb731d0cd168668a59b5c6a86b520630b81415fce78d6a` |
| delivery/freeze.json | 273 | `b115e62a65ab2b4e4e84e4b7f0ae73b7bf3a2cdd8463f398ee5284b9d80e6396` |
| delivery/offline.json | 4,631 | `3da1a4f384d52753f864256b1651c78fc2af9b392d0bebdf83105781d9b2519a` |
| delivery/pg16.json | 2,485 | `0271a32ad35c2ccc0a0ecee2da4e415964343e1cb747f35d402e97afdc2d3199` |
| delivery/pg17.json | 4,341 | `4e9f9bd3e4512a3e366b7df0abc4793b772da8dabc884f7bbf6365d6ea2de9cb` |
| delivery/pg18.json | 2,167 | `11904c2d3106e86bdfc9e3a8d8a144dcf165ba83b61f55c4a555b509858f9215` |
| delivery/review-ledger.json | 14,210 | `c2ffa38361b565b0df00db178014e3c8bedb8db9096c22db374a345db8bc6dad` |
| delivery/review-views.json | 16,532 | `f736b9c07f847be0cba03349b45a5144c8e3eb2a05183a366047d14c0b6befdd` |
| work/integration.json | 5,647 | `618eefc74d3f2bb03b661d476bbab06a7c703f322302acfca3d17c084c1b1590` |
| work/rebuild.mjs | 4,695 | `dda4ebbe22162d2ac7079c4bf34783dc0a13e42e7698d092a6ec09482c62e5cb` |
| work/compose.mjs | 4,238 | `85937959bfae3ae73379dbc5df8d84f579c609ef7910d3fe487ce7671557888e` |

`sha256sum -c delivery/SHA256SUMS` passes on its four entries (freeze.json, bundle, patch, work/rebuild.mjs) [run]. `delivery/r1/` holds the six evidence files of the superseded first freeze (section 7).

**The bundle and the patch each rebuild the tree [run].**

- Bundle: in a fresh repository holding only base `041155b`, `git bundle verify` passes (it requires `041155b`), and `git fetch <bundle> refs/heads/tessera-job-6.1-frozen` gives commit `543666c…` with tree `0cf85c386d122a898e7d742ce9324fd3b07abb8e`.
- Patch: `git read-tree 041155b && git apply --binary --cached delivery/tessera-job-6.1.patch && git write-tree` prints `0cf85c386d122a898e7d742ce9324fd3b07abb8e`.

Both equal the tree in `delivery/freeze.json` and in `work/integration.json`.

## 3. The goal, item by item

| # | Goal item | Status | What the candidate does | What blocks it |
|---|---|---|---|---|
| 1 | Admission operation: submit, decide, determine, withdraw, reassess as authorized operations; one transaction; rollback; append helper not public | **Not met** | One writer transaction rechecks grant, collection, policy, candidate and prior decision, appends decision, archive records, private evidence, receipt and one event per revision, and rolls back on a forced failure [att: review-ledger.json `operationReview` and its `transaction.mjs` check, 2/2] | D1: a recused curator decides by leaving the review out. D8: only decide and withdraw are on the public index; the append helper is reachable by deep import and writes with no grant |
| 2 | Retries: same reference, actor and request replays, also after a lost reply; changed input conflicts; one concurrent decision wins | **Not met** | Replay, lost-reply recovery and two-client races pass on PostgreSQL 16, 17 and 18 [att: pg16/17/18.json] | D6: after export and restore, a retry that drops the private input is answered as an identical replay |
| 3 | Current access: latest determination for the scope; an older allowance after a denial or restriction cannot pass; past Core records keep their pin | **Not met** | Works when the later determination has the identical scope, in either encoding; the historic pin is kept [att: both reviews, prior L1 "fixed"] | D7: a later denial or restriction on an overlapping but not identical scope is ignored by decide and by the views |
| 4 | Coverage gaps: each gap separate, own justification, stays incomplete; sealed justification private; missing sealed evidence reads as unknown | **Not met** | Missing, duplicated and wrong-clause sealed exceptions are refused; mixed public and sealed gaps are accounted separately [att: review-views.json check `more.mjs`] | D4: the sealed justification can be published word for word in the same decision. D6: a restored store confirms a retry whose private input it cannot know |
| 5 | Integration: export, read, import, discovery, search and inspect for all admission types with linked history; intake stays discoverable | **Not met** | Export, restore, discovery by type, head, history and revision for all nine admission types; `inspect --admission` works [att: review-views.json check `compare.mjs`] | D5: ordinary `inspect` exits 5 on any archive that holds an admission row, so the intake is not discoverable through it after any outcome. D9: public read types exclude admission rows |
| 6 | Privacy: no sealed content, ID or count in public output | **Not met** | Seeded controls keep sealed IDs, text and counts out of export, restored search and both admission inspect views [att: review-views.json limitations] | D2, D3, D4: three ways for sealed text to enter the public export |
| — | Release: one commit on `041155b`, frozen, bundle, patch, SHA256SUMS, offline check, PostgreSQL 16/17/18, non-author review | **Not met** | Commit, freeze, bundle, patch, checksums, offline check and the PostgreSQL matrix exist for the candidate (sections 2 and 5) | Both reviews say hold; the commit they reviewed is the only one |

A green column in "what the candidate does" is not a met item. Every item has at least one open defect of the kind the item itself forbids.

## 4. Open defects in the candidate (7 high, 2 medium)

Each was re-run in this revision against the candidate built from the bundle, through the product's own services (`createAdmissionCuration`, `createAdmissionOperations` with the fixture authorizer from `test/support/admission/fixtures.mjs`), on the memory store and on the PGlite-backed PostgreSQL store unless said otherwise. Results were identical on both. Source lines are in the candidate tree.

**D1 — high — a recused curator decides by omitting the review** (goal item 1; Contract 3 §41 "Curator conflict of interest"). Reviews: R2-L1, R2-V4.
- [run] A second curator records a review that recuses the first and designates itself. The first curator's decline that cites this review: `denied`. The same decline with `reviews: []`: `succeeded`.
- Cause: `src/persistence/admission-operations.ts:50` checks assignments only in the reviews the decision itself cites.
- Not re-run by me: R2-V4's second case, a cited review whose replacement is `pending`, accepted once the decision's own recusal list is cleared. The pending-replacement rule at `src/contracts/canonical/admission/rules.ts:167` looks only at the decision's own recusals [att: review-views.json].

**D2 — high — sealed text of another intake is accepted in a public rationale** (item 6). Reviews: R2-L2, R2-V1.
- [run] Intake A is published with sealed detail X; the candidate is on a second intake B; a decline whose rationale contains X: `succeeded`, and the exported archive contains X. Control, same rationale on a candidate of intake A: `invalid-record`, export clean.
- Cause: the prose check compares only with seals of the intake the record names (`src/persistence/admission-curation.ts:105`, call at `:122`). The suite expects exactly that: `test/support/admission/r2-prose.mjs:110`, "compares a record that names an intake with that intake only".

**D3 — high — timestamp-shaped sealed text passes the same-intake check** (item 6). Review: R2-V2.
- [run] Sealed detail `2037-06-30T08:04:27.913Z`. Decline on the same intake with rationale `Detail 2037-06-30T08:04:27.913Z`: `invalid-record`. Rationale equal to the bare timestamp: `succeeded`, and the export contains it.
- Cause: `src/persistence/admission-private.ts:57` drops every string of identity or timestamp shape from the text it checks, whatever field it is in.

**D4 — high — a sealed gap justification can be published in the same decision** (items 4 and 6). Reviews: R2-L4, R2-V3.
- [run] Intake with one sealed gap; Core decision carrying the private exception statement `Private exception JX8046703` for that gap and the same sentence as public rationale: `succeeded`, and the export contains the sentence.
- Cause: `src/persistence/admission-operations.ts:118` hands only the public records to the publication check; the private statements supplied beside the decision are never compared.

**D5 — high — ordinary inspect fails on any archive that holds an admission row** (item 5). Review: R2-V5; also noted by the worker who fixed held IDs.
- [run] Memory store. After publishing an intake and exporting: `node dist/cli/inspect.js --archive DIR --type intake-disposition --json` exits 0 with 1 item. After policy, submit, (determine,) decide and a second export, for each of declined, deferred, registry, core, both and partial: the same command exits 5 with `{"toolId":"tessera/0.1.0","reasonCode":"store-error","exitCode":5}`; `--subject <intake id>` and `--revision <disposition revision>` exit 5 too; `--admission --type admission-decision` exits 0.
- Cause: `src/cli/inspect.ts:108-113` loads an archive through the generic `appendRevisions`, which `src/persistence/memory-store.ts:139` closes to admission rows. The admission mode at `src/cli/inspect.ts:169-176` uses `restoreArchive` and works.
- Consequence for the goal: "Intake records stay discoverable after every outcome" fails for the ordinary CLI after all six outcomes tried.

**D6 — high — a restored store confirms a retry that dropped its private input** (items 2 and 4). Reviews: R2-L3, R2-V6.
- [run] Core decision with one sealed gap and its private exception. On the source store: identical retry `succeeded (replayed)`; retry without `privateIncompleteCoverage`: `conflict / operation-ref-reused`. After export and restore into an empty store: identical retry `partial / incomplete` (correct: unknown); retry without the field: `succeeded (replayed)`; retry with `[]`: `succeeded (replayed)`.
- Cause: `src/persistence/admission-ledger.ts:99-101` rebuilds the expected request from the retry itself when no private claim exists. Nothing extra is written, but changed input is acknowledged as the original.

**D7 — high — a later denial or restriction on an overlapping scope is ignored** (item 3). Raised by the judge of the previous round, not by either attached review.
- [run] Case (a): allowance over all 13 entries, Core decision, then on the next day a `denied` (or `restricted`) determination over 12 of those 13 entries is accepted. Afterwards `getArchiveRecord(...).latestAccess.result` is `allowed`, `searchAdmission({recordType: "core-archive-record"})` shows `allowed`, and a new candidate's Core decision pinned to the old whole-intake allowance: `succeeded`.
- [run] Case (b): allowance over the 12-entry subset; then a `denied` (or `restricted`) determination over all 13 is accepted; then the partial Core decision pinned to the subset allowance: `succeeded`; the Core view shows `allowed`; both determinations are listed `current: true`.
- Eight runs (two cases, two results, two stores), all as above.
- Cause: `src/admission/current.ts:79-80` keeps one access head per exact scope key. The suite states the design: `test/support/admission/r2-access.mjs:90`, "A narrower allowance is independent even though it shares the primary manifest."
- Why it is a defect and not a reading: the goal says "An older allowance after a denial or restriction cannot pass", and Contract 3 §37.1(5) (spec line 1409) says: "If a required restriction makes public download impermissible or unresolved, the candidate cannot be represented as ordinarily public-download-enabled Core admission." In both cases files under a current denial are represented as allowed.

**D8 — medium — public surface of the operation** (item 1). Raised by the judge of the previous round.
- [run] `import * as api from "dist/persistence/index.js"`: `createAdmissionOperations` is a function with methods `decide`, `withdraw`, `status`. `createAdmissionCuration` (which carries `publishPolicy`, `submit`, `assess`, `review`, `determine`, `reassess`), `searchAdmission` and `getArchiveRecord` are `undefined` there (`src/persistence/index.ts:34-35`). Submit, determine, reassess and the admission views are reachable only by deep import.
- [run] `appendAdmissionRecords` is not on the public index (the type test `test/support/admission/r2-types/consumer.mts:40` asserts that), but a deep import from `dist/persistence/admission-store.js` inside `store.transact` appended an admission-policy, an archive-candidate and an admission-decision with no actor and no grant; revisions went from 6 to 9. The candidate's own test does the same at `test/admission-store.test.mjs:169`.
- Two readings. If "not public" means "not exported from the public index", that sentence of item 1 holds. If it means "a consumer cannot call it", it does not. Under either reading three of the five named operations are not on the public index, so item 1 is not met as written.

**D9 — medium — public read types exclude admission rows** (item 5). Reviews: R2-L5, R2-V7.
- [run] A strict NodeNext consumer comparing `readArchive(a).revisions[0].recordType`, `(await db.head(id))?.recordType`, `(await db.revision(rev))?.recordType` and `(await db.listRevisions(0,1))[0].recordType` with admission tags: `tsc` exit 2, TS2367 on all four lines.
- Cause: `StoreReader` (`src/persistence/contracts.ts:541-549`) and `ArchiveContents` (`:657`) return canonical-only `StoredRevision` and `Head`, while the rows hold admission records at run time.

**Disposition of all nine: open.** None is accepted as a limitation. No commit addresses any of them.

Smaller known gaps, not counted as defects:
- A restored archive does not carry historical grants or private claims, so it can verify public status only [att: review-ledger.json R2-L3 impact].
- One uninterrupted `npm run test:postgres` on PostgreSQL 17 is not recorded (section 5.3).
- The prose check is a literal comparison. By the worker's own account it does not detect paraphrase, short partial quotes, text split across fields, or public text recorded before the seal [wr: b03-prose].
- Nobody measured the cost of the private scans under the writer lock, which the Job 6 report had flagged.

## 5. Evidence on the candidate

### 5.1 Rebuild

Section 2 [run]. The offline, PostgreSQL and review files each record the same rebuild with `node work/rebuild.mjs`, exit 0 [att].

### 5.2 Offline check

- [att: delivery/offline.json] Node 24.21.0, npm 11.19.0, vendored dependencies, network guard on. `npm run check` on the candidate: **2,303 tests, 2,303 passed, 0 failed, 0 skipped, 99 files, exit 0**, with local Unix-socket listening allowed.
- [att: same file] The first run, in an environment that refuses Unix sockets, gave 2,302 passed and 1 failed: `test/pg-client-socket.test.mjs:78`, `listen EPERM`. The same file fails the same way on the untouched base and passes on the base once sockets are allowed; the file is unchanged by the candidate. The two runs are reported separately and never added.
- [run] `node --test --test-concurrency=2 test/admission-*.test.mjs` on the candidate: **334 tests, 334 passed, 0 failed, 0 skipped, 27 files, exit 0**. This matches the admission count in offline.json and in both reviews.
- I did not run the full `npm run check` myself in this revision.

### 5.3 PostgreSQL 16, 17, 18

All three files name commit `543666c` and tree `0cf85c3` [att]. Servers were the `@embedded-postgres/linux-x64` packages, each checked against the registry's SHA-512, started on loopback TCP. I did not run a live server myself.

| Major | `SELECT version()` | `test/postgres/admission.test.mjs` | `npm run test:postgres` | Two-client race | File |
|---|---|---|---|---|---|
| 16 | PostgreSQL 16.16 | 102 passed, 0 failed, 0 skipped | 250 passed, 0 failed, 0 skipped | passed | delivery/pg16.json |
| 17 | PostgreSQL 17.12 | 102 passed, 0 failed, 0 skipped | 250 passed, 0 failed, 0 skipped, **in two parts: 168 + 82** | passed | delivery/pg17.json |
| 18 | PostgreSQL 18.7 | 102 passed, 0 failed, 0 skipped | 250 passed, 0 failed, 0 skipped | passed | delivery/pg18.json |

- PostgreSQL 17: the single `npm run test:postgres` command was killed twice by a 10-minute command limit (exit 143, then 124), with no failed case before either kill. The same nine suites then ran with the script's own flags in two parts on fresh clusters. So for 17 there is no record of one uninterrupted run.
- The admission file runs the four original suites and the eight repair suites on a real server, including two clients deciding one candidate under different decision IDs (one commits, the waiter conflicts) and the same request sent by two clients (one commit, one replay).
- These runs do not exercise D1–D9. The suites contain no case that fails on them; for D2 the suite asserts the defective behaviour, and for D7 it asserts that determinations on overlapping scopes are independent.

### 5.4 Independent reviews of the candidate

Two reviews of commit `543666c`, both declaring non-authorship, both rebuilding bundle and patch to `0cf85c3`, both running the 334 admission tests green on Node 24.21.0 before probing.

| Review | Verdict | New findings | Prior nine (L1–L6, V1–V3) |
|---|---|---|---|
| delivery/review-ledger.json | "Hold release." | 4 high (R2-L1 to R2-L4), 1 medium (R2-L5) | all nine "fixed" |
| delivery/review-views.json | "Hold release of 543666c…" | 6 high (R2-V1 to R2-V6), 1 medium (R2-V7) | all nine "fixed" |

How the eleven high and two medium findings merge into D1–D6 and D9:

| Defect | review-ledger | review-views |
|---|---|---|
| D1 recusal by omission | R2-L1 | R2-V4 |
| D2 cross-intake sealed text | R2-L2 | R2-V1 |
| D3 timestamp-shaped sealed text | — | R2-V2 |
| D4 private justification in public prose | R2-L4 | R2-V3 |
| D5 ordinary inspect exits 5 | — | R2-V5 |
| D6 restored replay without private input | R2-L3 | R2-V6 |
| D9 read types | R2-L5 (medium) | R2-V7 (medium) |

D7 and D8 are in neither review. They were found by the judge of the previous round and are confirmed in section 4. That the two reviews missed D7 is itself a limit of the review evidence: both marked the access finding L1 "fixed" after testing identical scopes only.

**A limitation both reviewers state is mistaken.** Each writes that no full Contract 3 text was in the checkout. It is there: `docs/architecture/canonical-data-contracts-and-domain-interface-specifications.md`, 195,349 bytes, in the base and unchanged in the candidate. `# Contract 3 — Archive Admission` is at line 1020, §28 at line 1022, §41 at line 1502 with 20 rows, §43 at line 1549 [run]. So neither review checked the candidate against §28–43 as a whole. They reviewed against the goal text, the code, the schemas and the §41 scenarios. A review of a repaired commit should read the contract.

Neither reviewer wrote product or test files of this goal by their own statement. I have no independent way to confirm who ran which target, and say so.

### 5.5 What I ran for this revision

On the candidate from the bundle, Node 24.21.0, npm 11.19.0: the rebuild checks of section 2; `npm run install:offline` and `npm run build` (exit 0); the 334 admission tests (exit 0); eighteen probe cases for D1–D8 (all showing the defect); one strict `tsc` consumer for D9 (exit 2). The probes are scratch files and are not delivered; section 4 gives the steps to repeat them.

## 6. Contract 3 §41 cases

`work/integration.json` maps the 20 rows of §41 to test titles, [att]. All 20 titles appear as passing tests in my own 334-test run [run].

| Row | §41 case | Test title |
|---|---|---|
| 1 | New upload submitted | §41.1 new upload and submission create no decision or archive |
| 2 | Core admission decision recorded | §41.2 Core pins every part and allowed scope and triggers download automatically |
| 3 | Historical Registry inclusion | §41.3 Registry claims no files and keeps the intake visible |
| 4 | Model in both collections | §41.4 both creates reciprocal links across distinct scopes |
| 5 | Public model not admitted | §41.5 public source and high downloads still permit decline |
| 6 | Publisher disappeared | §41.6 publisher disappearance records loss risk without transferring rights |
| 7 | Popularity high, significance unclear | §41.7 popularity alone leaves significance open |
| 8 | Significant model, files unavailable | §41.8 unavailable historic files enter Registry without intake |
| 9 | Partial artifact package | §41.9 partial accounts for an excluded missing entry |
| 10 | Unknown redistribution rights | §41.10 unknown access blocks Core and leaves the candidate open |
| 11 | Conflicting authenticity evidence | §41.11 conflicting authenticity evidence and uncertainty survive the decision |
| 12 | Integrity mismatch | §41.12 integrity mismatch stays separate from the reference fingerprint |
| 13 | Storage receipt only | §41.13 a storage receipt alone proves neither admission nor retrievability |
| 14 | Admission policy changes | §41.14 an effective policy change requires explicit new review and preserves the old pin |
| 15 | Declined, then new evidence | §41.15 reconsideration links new review and evidence to the decline and rejects a stale prior |
| 16 | Curator conflict of interest | §41.16 recusal requires an authorized designated replacement |
| 17 | Index reports stale status | §41.17–18 denied supersedes an exact-scope allowance under another ID |
| 18 | Legal/privacy restriction after admission | §41.17–18 restricted supersedes an exact-scope allowance under another ID |
| 19 | Deletion request affecting one operator | §41.19 one operator's deletion request preserves admission evidence and leaves independent copies unresolved |
| 20 | Decision operation times out | §41 row 20: lost database COMMIT reply recovers the durable decision through status |

Caveats, which matter:

- **Rows 17–18** are mapped to the two variants (denied, restricted) of one template test, `test/support/admission/history.mjs:239`, not to one test per row. That test covers a later determination with the *identical* scope. It passes while D7, the overlapping-scope case, is open. Row 18 passing does not show that a restriction after admission is honoured.
- **Row 16** passes while D1 is open: the test cites the review; the defect is reached by not citing it.
- **Row 3** says the intake stays visible; it checks discovery through the store, not the ordinary `inspect` CLI on an exported archive (D5).
- A row with a passing test shows that one scenario works. It does not show the goal item behind it is met.

The goal's test list beyond §41 (each outcome and gate, mixed public and sealed gaps, stale determination, stale prior decision, unauthorized actor, foreign collection, retry, lost reply, concurrency, mid-write failure) is covered by the suites named in review-ledger.json's fifth check and review-views.json's fifth check [att]. Not covered by any test in the candidate: the nine open defects.

## 7. How the candidate came about

- **Start.** Base plus Job 6's `src/`, `schemas/` and `test/` gave tree `8a55a16a…` as the goal requires (section 2).
- **First freeze, superseded.** Commit `8f1488f94b6e1e6334a20b2444978ed40da500d6`, tree `bc717bd0e8a115e2d0c71beebec5fd03ba4779f7`, parent `041155b`, 58 files, +11,451 −100. I rebuilt it from its bundle and its patch in episode 5. Its evidence is kept under `delivery/r1/` [att]: offline check 2,229 tests, 2,226 passed, **3 failed** (two were regressions in old intake tests caused by new runtime imports); PostgreSQL 16 never ran live; PostgreSQL 17.12 and 18.7 passed 74 admission cases and 222 in the full PostgreSQL run; two reviews of it, one saying "Hold release" and the other "changes required before release", with five high and three distinct medium findings between them (L1–L6, V1–V3).
- **Repair round.** Eighteen targets repaired the nine findings and the two regressions, added eight test suites, integrated, froze the candidate `543666c`, and ran offline, PostgreSQL 16/17/18 and two new reviews on it. Both new reviews confirm the nine earlier reproductions fixed, and found the new defects of section 4.
- **End.** That used the fifth and last episode. Goal budget at the end: 41 of 50 items, 5 of 5 episodes. Nothing further was started.

## 8. What closes the goal

This write-up step may change one file, this report. It cannot commit to the goal repository, and the author of a repair cannot supply its non-author review. So the remaining work is listed here for the requester to order as a further round.

1. **Repair, as one new product commit on `041155b`** (the candidate's tree plus these changes), each with a regression test on both stores and in `test/postgres/admission.test.mjs`:
   - D1: resolve the assignments that apply to the candidate, policy and scope from the transaction snapshot, whatever the decision cites; apply the pending-replacement rule (`src/contracts/canonical/admission/rules.ts:167`) to cited reviews too.
   - D2, D3, D4: compare all author-worded public text with every held seal in the store, not only the named intake; exempt identity and timestamp strings by field path, not by shape; compare public text with the private justifications supplied in the same request and those already held. Reverse the expectation at `test/support/admission/r2-prose.mjs:110`.
   - D5: load archives for ordinary inspect through `restoreArchive`, as the admission mode already does; test the existing queries on a mixed archive for every outcome.
   - D6: when a restored store holds no private claim for a decision, answer every retry of it as incomplete, including one with the field omitted or empty.
   - D7: make decide and the views consult every current determination whose scope overlaps the requested or pinned scope; a denial or restriction on any covered entry blocks or shows. Replace the expectation at `test/support/admission/r2-access.mjs:90`. Past Core records keep their pin.
   - D8: export submit, determine, reassess and the admission views from the public index as one authorized surface; decide with the requester whether "not public" also means closing the deep import (a package `exports` map would do it).
   - D9: widen `StoreReader` and `ArchiveContents` read types to the full row union; keep generic writes canonical-only.
2. **Freeze** the new commit; attach bundle, patch and SHA256SUMS; show both rebuild its tree.
3. **Run** the full offline check and PostgreSQL 16, 17 and 18 on that commit, with one uninterrupted `test:postgres` run per major.
4. **Review** that exact commit by a non-author, against Contract 3 §28–43 read from the file named in section 5.4, with findings by severity.

Until steps 1–4 exist for one commit, there is nothing to merge.

## 9. Sources and how far each can be checked

- **Checked by me in this revision [run]:** everything in section 2, the 334-test run, and all nine defects.
- **Attached and open to anyone [att]:** the thirteen files of section 2 and the six under `delivery/r1/`, at trunk commit `e5866f22`.
- **Not attached [wr]:** the 28 results handed to this write-up. They are the workers' own accounts; the verifier checked their paths and bytes only. Statements here that rest on them alone: the prose check's undetected classes (b03-prose), and the budget figures of section 7, which come from the goal record. No conclusion in sections 1, 3 or 4 depends on them. Their SHA-256, so they can be matched if published:

| Input | SHA-256 |
|---|---|
| root-1-01 | `62769b249630d615c54b19dc65a98bc92a9f980703accf75b602f13dc0d861d2` |
| root-1-02 | `10e1169fce52cbfe33d45fe124f1f408393b32a510a4b9d62187a2c6c3b616f0` |
| b03-access | `6df82ff24e3a51af389b01411d36a2a33c142bc19412c388e4c3d82d9acdccf0` |
| b03-reassess | `7067d9f3c67f8ca92aed7a43de18f0c47d90d44bc80a50d75186ee12a0ecb293` |
| b03-paging | `27dff64bd13877c79654848bf54294b831cb2aacd626cfef30f106a5ad2de434` |
| b03-loaders | `66551ab761c08d5a12bac6ef318ec656f78254c0074b0cba1650afa7c2e2e337` |
| b03-held-ids | `b7eef7b40d183d16014e5e89c854126000175daf1e9323f0e2fcff16df65dd8d` |
| b03-recusal | `f12c4f5396c76f9abd7ad5cc169ae233a979d093d2433d6b8e6c8331d8276854` |
| b03-prose | `21a79cc9376a8f7e61b7b7170d9141fd2ea7af9bdf86928864a6af9b52f7059b` |
| b03-retry | `b8b80bfced138fa6aca5781e46e6dee9dce6dabdd89591da5aed3e27f1fa20d6` |
| b03-types | `52da9fd3aa70e09ac484749518cfba1f3ff669701a55cccd0593471359da7bf5` |
| b03-privacy-core | `b9ad106ad7e00d61480bb8123705ade7a8d960e3a4f470544ca8d7fa03a1b83c` |
| b03-integrate | `a1307290db6af328daecd81b777a4e12558124d7e4210d4d9db0c0842dca722f` |
| b03-freeze | `b3d0e6556655b1e916526e4b6c9098558cd5ffc09c3a9bc6f7ed3f8ba85e25b1` |
| b03-offline | `c70ac41746e3b1eef5fc3ef6ea229b2773829788bed6fef189d87ec5f885f9ec` |
| b03-pg16 | `908a67adc39bda138cd563ff61a900a8772b56fda0050756b5bb18d6f45849a2` |
| b03-pg17 | `1f5e7023046abf47a445109ad4fd915d23b735eba3025faa36aee9a97f50e8a9` |
| b03-pg18 | `fe38c565574e3a31c17fd291da86dd1fd92402725e3f033738dac0586b05f234` |
| b03-review-ledger | `42e1f07d8df4b8b86be6720f70e1e343f9f910ae866f2bb43d2fc9000a105b74` |
| b03-review-views | `28c6233fba1e66a71321745610b8c4993fc79ceafb7633261b8d8e7b3bd06a21` |
| b02-integrate | `7e7813514bc292a691dd8bf4e47c7a7558829e5567438e33904d9d132c7f524b` |
| b02-freeze | `a5982fa3eb583ce78cf7cfe6f4d777cf157567ea5f7fcb9a43e9e3a39992e992` |
| b02-offline | `761dd1593b21cb86f6cb7746b43d49ae4123003d2a5ed64e9e2205404e64140f` |
| b02-pg16 | `caad58333b1506a2ac40701289d771eb9183f1a9d0d7a8b28e6dedd59150e9ed` |
| b02-pg17 | `d9425f623c08209762741a4deb2ff516bbef938e2024001d59135a2574e4e495` |
| b02-pg18 | `6501cba45c09b702317c6ae7da679c85617419d8795778e033eeaa989041e27e` |
| b02-review-ledger | `91d71085f82ee78ca4bd52924626a4019a0bd0af98f66ad58be9a2eea8fdfb7b` |
| b02-review-views | `a2b0ed6cfeb96a8e5f675c0789e1db6444d3c873094f70a64d2da8dcc5bcd7de` |

One worker statement is contradicted by the evidence and is not relied on: the integration record lists the recusal finding L4 as "fixed" and the reviews agree for the exact earlier reproduction, yet D1 shows recusal is still avoidable. "Fixed" in `work/integration.json` and in the reviews' `prior` lists means only that the earlier reproduction no longer works.

## 10. This revision

**Changed in the report.**
- Every defect D1–D9 is now backed by my own run on the candidate, on both stores, not only by the reviews and the previous judge. Before, D1, D4, D6 and D9 rested on the attached reviews alone.
- Section 8 now states the repair per defect, with the tests whose expectations must be reversed.
- The path of the pending-replacement rule is corrected to `src/contracts/canonical/admission/rules.ts:167`.
- All figures were re-derived from the attached files and the rebuilt candidate.

**Not changed: the product.** The goal repository head is still `e5866f22e1c79b28fdff208d5089a92555eb2f04`. The only frozen commit is still `543666c34617e77e80f4edbb598c2b8c3706871d`. Both attached reviews still say hold. The judge's open finding, that the deliverable reports a candidate that must not ship and not the release the goal defines as done, is correct, and this report does not answer it; it can only state it. It closes with the four steps of section 8 and with nothing less.
