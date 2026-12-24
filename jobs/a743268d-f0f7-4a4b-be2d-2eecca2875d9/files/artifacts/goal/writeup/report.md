# Tessera Job 2 R5 — Close Budget Review Findings: delivery report

## 1. Result

One new commit on top of R4 closes items 1–5 of the goal. It is packaged as a self-contained Git bundle with a patch and `SHA256SUMS`. Three independent audits of the final commit left no high or medium finding open, and the audit of items 1–5 passes all five. Low findings and notes remain open and are listed in section 6.4.

| | |
|---|---|
| Base (R4), confirmed first | `727cfa9f8dcdfe867a2a42dcb6cf98b2f423d98f`, tip of `feature/job2-r4-bounded-lineage` on `https://github.com/khaed1/Tessera`, parent `6c15f1dc58863a3d0f23cb5351c3655adc7ab255` (R3) |
| R5 commit | `e8292f45e5189b076bcb72cb92c1f7ba3cb69c07` |
| R5 tree | `dc9c1e2cfd4b1c422fa4f6994636c3e74d780f16` |
| Parent of the R5 commit | `727cfa9f8dcdfe867a2a42dcb6cf98b2f423d98f` only; `git rev-list --count 727cfa9..e8292f4` is 1 |
| Subject | "Bound lineage grouping and stabilize record-set validation order" |
| Where the files are | goal repository `https://github.com/identity-md-launches/goal-3872-tessera-job-2.git`, commit `f0d995a2cf26d00a0047166879e5445f1fa98883` (tip of `main`), folder `delivery/` |
| Bundle ref | `refs/heads/tessera-r5` (the only ref in the bundle) |
| Local strict check | R4 765/765, R5 797/797, exit 0 in five separate runs (section 4) |
| Default work limit | 10,000,000, unchanged (`src/contracts/canonical/budget.ts` has no diff) |

Not done, and not claimed:

- No hosted CI ran. Every result here is a local run.
- Nothing was pushed, no PR was opened and nothing was merged on `khaed1/Tessera`. The owner imports the bundle.
- `delivery/REVIEW.md` in the package was written before the final audits and still says an external review of the replacement is outstanding. The final audits ran afterwards. Their findings are in section 6 of this report; their full texts are goal results (section 8), not files inside `delivery/`, and `SHA256SUMS` does not cover them.
- The `shortcut95` fixture is a reconstruction. `delivery/REVIEW.md` of goal-3863 was never available to this goal, so the fixture cannot be shown equal to that review's input.
- The low findings and notes of section 6.4 are not repaired.

## 2. The package

### 2.1 Files in `delivery/` at goal commit `f0d995a`

| File | Bytes | SHA-256 |
|---|---:|---|
| `tessera-r5.bundle` | 6,048,284 | `713532958fb6c81dc496c4fe7cb1346dc43e86c3fc78668f2fa979eb13677908` |
| `tessera-r5.patch` | 48,631 | `b7453d4a0c3b4eab0af1ce472b7404a903e73fa85b9c24f871d9246cd99b7fea` |
| `SHA256SUMS` | 1,281 | `3577f48645187705bf1a092de4f4ad0c94aa1a26d43a904afd6a910663442efa` |
| `manifest.json` | 649 | `81d25bb85f2de426f6ea5cab573fcf31b7b0d7b860c7e942a810724bfcd8e63c` |
| `REPORT.md` (the repair worker's report) | 10,739 | `5bccdc2672a9fa4c934e7086512e713ad5d6a181187919a4e28211ec25b02d85` |
| `REVIEW.md` (integrator's review, predecessor dispositions) | 4,983 | `bbd5ce8d22b440975c750181cadd2a551d4c05dee651a4073c254d383dfc1255` |
| `measurements/r4.json` | 119,031 | `979c0ef60177abd6b12a89a28cbb1bad7f45f7465af81d5de0eccb538b912b3f` |
| `measurements/f1-only.json` | 122,308 | `3f63da5ccde4eefc2bbc124736ca3f55ca79359c335f8b1d4cd6090910dcb5f2` |
| `measurements/canonical-only.json` | 119,373 | `b33a592238a58c74f7e30e37f1a1c4a9fa1d52fc697e1dd84996c04fe18011bc` |
| `measurements/combined.json` | 122,384 | `b1269fda8df22ac9a2e838090e232f59675fb20ba878edd1559ccf6cbcfaffd1` |
| `reviews/predecessor/findings.md` | 14,000 | `d2b709c5a41832c5dfcd966575f8db1f8080f79d7440cd5edfc965eeea17d8ff` |
| `reviews/predecessor/callers.md` | 21,708 | `6ed62311e06ca8a962970329966b7f4c0983c15f44c89cc3afa787d1bc0fae54` |
| `reviews/predecessor/order.md` | 29,582 | `419b3eac962242d18f764810a263bfbeb8abf6f6c77ae2dcc6bdeeae6fc1f07f` |
| `reviews/predecessor/budget.md` | 13,468 | `83cc0744f3a7c7513e577fdef6eb288bcb36cf11ee2e9b0c3c7cdc22952b617a` |
| `reviews/predecessor/package.md` | 24,442 | `d98bbb685c566c452dcec7b4268b783f2d7e56891a8ba3f2c049621c862a9af6` |

`SHA256SUMS` lists the other 14 files. The folder is 6,700,863 bytes. The bundle carries the full history (309 commits), so it needs no prior clone.

The goal repository also holds `candidate/`, `overlay/`, `append/` and `review/`. They are staging and the superseded first candidate (`0bc39f0`). Import only `delivery/tessera-r5.bundle`.

### 2.2 Verify and import

```sh
git clone https://github.com/identity-md-launches/goal-3872-tessera-job-2.git goal
git -C goal checkout f0d995a2cf26d00a0047166879e5445f1fa98883
(cd goal/delivery && sha256sum --strict -c SHA256SUMS)             # 14 OK
git init -q --bare empty.git
git -C empty.git bundle verify "$PWD/goal/delivery/tessera-r5.bundle"  # one ref, complete history

# in a Tessera clone
git fetch /path/to/goal/delivery/tessera-r5.bundle refs/heads/tessera-r5
git log -1 --format='%H %T %P' FETCH_HEAD
# e8292f45e5189b076bcb72cb92c1f7ba3cb69c07 dc9c1e2cfd4b1c422fa4f6994636c3e74d780f16 727cfa9f8dcdfe867a2a42dcb6cf98b2f423d98f
TESSERA_STRICT_RUNTIME=1 npm run check                             # Node 24.21.0, npm 11.19.0, on that commit
```

The patch is the alternative: `git checkout 727cfa9 && git am tessera-r5.patch` gives the same tree `dc9c1e2c…`. The commit id then differs, because the committer and date are the importer's.

### 2.3 Package checks, and who ran them

| Check | Result | Run by |
|---|---|---|
| `git ls-remote` on `khaed1/Tessera`, branch `feature/job2-r4-bounded-lineage` | `727cfa9f…` | every worker before starting, and the write-up run |
| All 14 `SHA256SUMS` entries, checked inside `delivery/` | 14 OK | pin (twice), repairs audit, package audit, write-up run; the requirements audit compared all 15 pinned files by size and SHA-256 |
| `git bundle verify` in an empty repository | okay, one ref, complete history | pin (twice), repairs audit, package audit, write-up run |
| Clone or fetch from the bundle file: tip, tree, sole parent | as in section 1 | pin (twice), all three audits, write-up run |
| `git fsck --full` on that clone | exit 0 | pin (twice), repairs audit, package audit (with `--strict`), write-up run |
| `git rev-list --count 727cfa9..HEAD` | 1 | pin (twice), package audit, write-up run |
| `git apply --index tessera-r5.patch` on R4, `git write-tree` | `dc9c1e2cfd4b1c422fa4f6994636c3e74d780f16` | repairs audit, package audit, write-up run |
| `git am tessera-r5.patch` on R4 | same tree, parent R4 | package audit |
| No submodule, no committed `node_modules`, `dist/` or cache | none found | package audit |

"Write-up run" means the checks made while writing this report, on Linux x64 with Node 24.21.0 and npm 11.19.0 installed from the npm registry into a scratch folder.

## 3. What changed

Eight files, 690 insertions and 51 deletions against R4.

| File | + / − | Change |
|---|---:|---|
| `src/contracts/canonical/lineage.ts` | 44 / 12 | Item 1. Only `unionOf`, `cyclicGroups` (with a new inner `join`) and the one other `unionOf` call change. |
| `src/contracts/canonical/record-set.ts` | 88 / 17 | Item 5, and the option comment for item 3. |
| `docs/contracts/records.md` | 29 / 13 | Items 1, 3 and 5 in the budget section of the record guide. |
| `test/canonical-lineage-budget.test.mjs` | 431 / 8 | 30 new tests; the R3 parity generator moved into a reusable helper. |
| `test/canonical-order-ties.test.mjs` (new) | 40 / 0 | One test for item 5. |
| `test/canonical-relationships.test.mjs` | 28 / 0 | One test for item 5. |
| `test/canonical-conformance.test.mjs` | 1 / 1 | One expected path, justified in 3.6. |
| `test/support/canonical/shortcut95.json` (new) | 29 / 0 | Item 2 fixture, 546 bytes. |

`budget.ts`, `derivation.ts`, the schemas, scripts, `package.json` and the vendored packages have no diff. In `lineage.ts` the component search, the reading search, `closingEdges` and `cycleThrough` have no diff. No persistence, API, workflow, Hub, network, blockchain, schema or identity code changed, and no architecture document.

### 3.1 Item 1 (F1): grouping spends the shared budget

`checkLineage` hands `cyclicGroups` the same `spend` callback that derivation and the lineage search use. One step is spent per item visited:

| Work | Steps |
|---|---|
| `unionOf` | 1 per head (null heads included) + 1 per parent |
| Projection onto the component graph | 1 per union vertex + 1 per parent |
| Numbering component members | 1 per member |
| Dropping edges between components | 1 per head + 1 per parent, kept or dropped |
| Root selection | 1 per projected head |
| `groupOf` | 1 at entry, 1 per link followed, 1 per link compressed |
| `join` | 1 per attempt, joined or not |
| Final grouping | 1 per head scanned for the first non-null one, `groupOf` again, 1 per group returned |

`join` takes two roots, puts the smaller group under the larger and adds the sizes (union by size). `groupOf` compresses the path it walked. The order of the groups still follows the first assertion of each group, so union by size does not change the search order.

Tests, in `test/canonical-lineage-budget.test.mjs`:

- `budget: grouping work alone exhausts the budget and never accepts` (line 417). A valid 74-record set: six two-head forks chained over pairs of models, with 40 shared parents outside every cycle. The test attributes every charge by call stack. The set costs 1,364 steps on R4 and 3,006 on R5 (grouping worker, measured again in the write-up run). The test picks its limit at run time; it comes to 2,186, which stops at a `groupOf` charge while grouping is still running, before any search or explanation. R4 accepts the set at 2,186. R5 rejects it there, and the grouping worker's sweep of every limit from 1,364 to 2,187 gave the same: R4 accepts, R5 rejects with one issue. The test then checks that the same limit is enough when only the grouping charges are left out, that the public validator accepts at 3,006 and rejects at 3,005 and at 2,186 with exactly one root `validation-budget-exceeded`, and that `parseRecordSet` throws the same issue.
- `budget: exact step costs cover every grouping charge` (line 477). Three small sets must decide at exactly 39, 626 and 167 steps and be exhausted one step below. This was added after a predecessor review showed that most charges could be deleted without a test failing (section 6.5).

### 3.2 Item 2 (F2): `shortcut95`

`test/support/canonical/shortcut95.json` holds 27 assertions that expand to 95 records. It is R4's `diamondChain(12)` with three assertions changed: the first merge becomes `[1, 37, 2, 3]`, `[37, 38]` becomes `[37, 1, 39]`, and the last fork becomes `[[39, 40], [40, 38]]`. The fixed shortcut 1 → 37 → 1 lets the reading search finish at once (after 504 steps on R4, per the shortcut95 worker). The explanation of edge 38 → 1 then needs both heads of one fork, which no reading allows, and runs out of budget.

`budget: shortcut95 exhausts the default during cycle explanation` (line 494) calls `checkLineage` with the real default budget and requires a `BudgetExceeded` whose stack names `cycleThrough`. It then requires `validateRecordSet` to return exactly one root `validation-budget-exceeded` with limit 10,000,000 for the committed order and for the reversed order. The plain `diamondChain(12)` does not pass this test: it also exhausts the default, but in the reading search, never in `cycleThrough` (shown by the shortcut95 worker and again by the requirements audit).

Provenance: the test comment says "The original review input was unavailable. This fixture is a reconstruction from diamondChain(12)." The JSON file itself carries no such note.

### 3.3 Item 3 (F3): `{ workLimit: undefined }`

`docs/contracts/records.md` now says: "For both functions, passing `{ workLimit: undefined }` is equivalent to passing `{}` or omitting the options argument. All three select `DEFAULT_WORK_LIMIT` (10,000,000 steps)." The comment on `RecordSetOptions.workLimit` (`record-set.ts:116`) says the same. The code is R4's `const { workLimit = DEFAULT_WORK_LIMIT } = options;` (`record-set.ts:145`).

`budget: omitted options, {} and { workLimit: undefined } select the same default` (line 597) checks the three forms on both functions: an accepted set comes back as the same array, and `diamondChain(12)` is rejected with limit 10,000,000 (or thrown, for `parseRecordSet`).

One limit, found by a predecessor review and reproduced by the repairs audit: a TypeScript consumer compiling with `exactOptionalPropertyTypes` cannot write `{ workLimit: undefined }` (TS2375), because the declaration is `readonly workLimit?: number`. This is the same in R4. The equivalence is a run-time fact. Declaring `workLimit?: number | undefined` would remove the caveat; that is a type change left to the owner.

### 3.4 Item 4: mixed set

`budget: lineage exhaustion rolls back a completed derivation cycle in a mixed set` (line 522) builds 55 records: a real two-artifact derivation cycle, `diamondChain(6)` and one dangling `previousRevisionId`. At `workLimit: 1000` derivation finishes and finds its cycle in 4 steps, then lineage runs out (the integration worker measured the refused charge at 995 + 6). The result is exactly `dangling-reference` and one root `validation-budget-exceeded` with limit 1000: no `derivation-cycle`, no `lineage-cycle`. Controls in the same test show that at the default limit the set gives `dangling-reference`, `derivation-cycle` and two `lineage-cycle`, that the derivation part alone completes under 1000, and that the lineage part alone exhausts it. It runs in builder order, a fixed shuffle and `revisionId` order, and the `dangling-reference` path follows the caller's index each time.

No source change was needed for this item. R4 already recorded the error count before both cycle checks and cut back to it on exhaustion (`record-set.ts:357–366` in R5).

### 3.5 Item 5: order independence

`validateRecordSet` now works over one canonical order of the caller's indexes (`validationOrder`, `record-set.ts:91–107`): by `revisionId` in UTF-16 code-unit order, then by a content key that ignores property order, then by the record's `JSON.stringify` layout, then by caller index. The last key only decides between copies with the same content and the same layout.

- The relationship passes loop over that order and write issue paths with the caller's index.
- `checkDerivation` and `checkLineage` get the records as a sorted view. `atCallerIndex` then rewrites the leading index of each issue's `path` and `instancePath` to the caller's index. Nested segments are kept.
- The caller's array is never reordered or copied into the result: on success `value` is the array that was passed in.
- If any record fails its own schema check, only those issues are reported, as in R4. Each record's issues stay together in validator order. The records are stable-sorted by their issue keywords joined with a newline.

With this, the verdict, the ordered list of issue codes and the step count are the same for every order of the same records at the same limit.

Tests:

- 25 `permutations:` tests (lines 335–402): `diamondChain` and `interlocked` budget fixtures in builder order, reversed and under seeded shuffles; the 600 + 600 generated parity sets; duplicate revisions and tied heads; mixed and nested paths; an invalid member; exact-limit boundaries; exhausted cases. They compare verdict, codes (as a sorted list, see note N3 in 6.4) and step count across orders, check that paths resolve to the right record in the caller's array, that inputs are not mutated and that the accepted value is the caller's array.
- `record set: equal-content records with different property order keep issue-code order` (`test/canonical-order-ties.test.mjs:6`), six permutations.
- `record set: invalid members keep keyword order and caller paths under permutations` (`test/canonical-relationships.test.mjs:152`), six permutations.

### 3.6 Existing tests: all 765 kept, two edited

All 765 R4 test names are present in the R5 run, compared by full name with multiplicity (package audit, requirements audit and the write-up run: 0 missing, 32 added: 25 `permutations:`, 5 `budget:`, 2 `record set:`). The nine golden digests in `test/canonical-lineage-budget.test.mjs` are unchanged and in the same order: `c9281b79044ce9cb adb05e0c93c0078d 709c457914d081f4 4ee96d85eda642a6 5885367ec6249096 bea3c5e3d1b7040a 5b18b78c673f4d94 a7b54944c10ad2f3 f77338de61912129`.

Two existing tests were edited:

1. `test/canonical-conformance.test.mjs:51`. For the reversed set the expected `ambiguous-model` path changes from `/3/modelId` to `/2/modelId`. The set is `[resolved, fork (revision 10), second, model]`. In caller order R4 flags the fork at `/1`. Reversed, the fork sits at index 2, but R4 flagged `resolved` at index 3, only because it came later in the array. R5 flags the fork in both orders. This is the behaviour item 5 asks for.
2. `R3 parity: generated lineage and derivation sets`. The inline generator moved into `seededPick(1)` and `parityPairs()` so the permutation tests can reuse it. Seed, draw order, assertions and expected summary are unchanged (`319 / 882 / a7b54944c10ad2f3` and `189 / 1039 / f77338de61912129`).

### 3.7 Behaviour that differs from R4

Each difference follows from item 1 or item 5.

- A caller whose array is not in `revisionId` order now gets the result R4 gave for the sorted array. In every measured case that R4 decided within its limit the verdict is the same; which record a diagnostic names, and how many cycle issues are listed, can differ from R4. On the shuffled parity sets the issue totals move from 879 to 882 (lineage) and from 1,007 to 1,039 (derivation), with the same 319 and 189 accepted (package audit, note P-N1).
- For sets in `revisionId` order, which includes every R4 budget fixture as built, results are identical to R4: all 39 original-order default rows of the probe have the same result hash in R4 and R5, and the requirements audit found every issue field equal on all 1,200 parity sets.
- Grouping costs steps, so a set costs more than in R4 (section 5). An explicit `workLimit` tuned to R4's exact cost can now be too small. Such a set is rejected as undecided, never accepted.
- Issues of individually invalid records are grouped by record and ordered by keyword sequence; R4 listed them in caller order.

## 4. `TESSERA_STRICT_RUNTIME=1 npm run check`

Every run used Node 24.21.0 and npm 11.19.0, a separate checkout for each build, and the project's own runner: offline install of nine vendored packages, typecheck, clean build, tests under the network guard. All exit codes are 0.

| Run | Build | Test files | Suites | Tests | Pass | Fail | Cancelled | Skipped | Todo | `duration_ms` | Wall |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Repair worker (built the commit) | R4 | 23 | 13 | 765 | 765 | 0 | 0 | 0 | 0 | 33574.236827 | — |
| | R5 | 24 | 13 | 797 | 797 | 0 | 0 | 0 | 0 | 33775.515570 | — |
| Requirements audit (macOS arm64) | R4 | 23 | — | 765 | 765 | 0 | — | 0 | — | 14.09 s | — |
| | R5 | 24 | — | 797 | 797 | 0 | — | 0 | — | 14.65 s | — |
| Repairs audit (Linux, 32 CPUs) | R4 | 23 | — | 765 | 765 | 0 | — | 0 | 0 | 14,650 ms | — |
| | R5, run twice | 24 | — | 797 | 797 | 0 | — | 0 | 0 | 15,457 and 15,598 ms | — |
| Package audit (Linux x64, 4 CPUs) | R4 | 23 | 13 | 765 | 765 | 0 | 0 | 0 | 0 | 57864.274393 | 67.36 s |
| | R5 | 24 | 13 | 797 | 797 | 0 | 0 | 0 | 0 | 59431.519873 | 68.18 s |
| Write-up run (Linux x64) | R4 | 23 | 13 | 765 | 765 | 0 | 0 | 0 | 0 | 14038.771096 | 16.10 s |
| | R5 | 24 | 13 | 797 | 797 | 0 | 0 | 0 | 0 | 14749.890904 | 16.85 s |

A dash means the report of that run does not give the figure. Last lines of the write-up run:

```
R4:  ℹ tests 765  ℹ suites 13  ℹ pass 765  ℹ fail 0  ℹ cancelled 0  ℹ skipped 0  ℹ todo 0  ℹ duration_ms 14038.771096
     [check] OK: 765 tests passed (765 pass, 0 skipped, 0 todo) in 23 suite(s)
R5:  ℹ tests 797  ℹ suites 13  ℹ pass 797  ℹ fail 0  ℹ cancelled 0  ℹ skipped 0  ℹ todo 0  ℹ duration_ms 14749.890904
     [check] OK: 797 tests passed (797 pass, 0 skipped, 0 todo) in 24 suite(s)
```

797 = 765 + 32. In the write-up run R5's suite took 0.7 s longer than R4's (about 5%); it has 32 more tests. Durations differ by a factor of four between machines, so only pairs from one run compare.

## 5. Step counts and timings, before and after

### 5.1 Method

`measure/probe.mjs` (in the goal repository at `f0d995a`, SHA-256 `d770257cae522528ede43fb359a7184883348f0e22d563524de65f1467d5cf05`) embeds R4's fixture builders, so a build's own test edits cannot change the inputs. It measures 152 rows: each fixture in builder order and in one seeded shuffle, at the default limit and at explicit limits around R4's exact costs. Steps are counted in a separate process that observes the real budget. Timings are the median of five clean samples after two warm-ups.

Four builds separate the two fixes:

- **R4**: `727cfa9`.
- **F1 only**: R4 with only `lineage.ts` taken from R5.
- **Order only**: R4 with only `record-set.ts` taken from R5.
- **R5**: `e8292f4`.

The delivered files are `delivery/measurements/{r4,f1-only,canonical-only,combined}.json`. The package audit and the write-up run each rebuilt the four builds and reran the probe: all 608 rows equal the delivered ones in every field except the timings. The figures below are from the write-up run.

### 5.2 Default limit, cases decided within it

Steps to decide. A cell with two numbers is builder order / shuffled; one number means both orders cost the same. "F1 Δ" is F1 only minus R4 in builder order. "Order Δ" is R5 minus F1 only on the shuffled input, the change that item 5 makes once grouping is charged. The last column is the median time in builder order, R4 → R5.

| Case | Records | R4 | F1 only | Order only | R5 | F1 Δ | Order Δ | ms, R4 → R5 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `diamondChain(1)` | 18 | 188 | 278 | 188 | 278 | +90 | 0 | 0.241 → 0.250 |
| `diamondChain(2)` | 25 | 521 | 650 | 521 | 650 | +129 | 0 | 0.262 → 0.280 |
| `diamondChain(3)` | 32 | 1,308 | 1,476 | 1,308 | 1,476 | +168 | 0 | 0.250 → 0.257 |
| `diamondChain(4)` | 39 | 3,447 | 3,654 | 3,447 | 3,654 | +207 | 0 | 0.409 → 0.402 |
| `diamondChain(5)` | 46 | 10,306 | 10,552 | 10,306 | 10,552 | +246 | 0 | 0.694 → 0.639 |
| `diamondChain(6)` | 53 | 35,533 | 35,818 | 35,533 | 35,818 | +285 | 0 | 1.542 → 1.576 |
| `diamondChain(7)` | 60 | 136,984 | 137,308 | 136,984 | 137,308 | +324 | 0 | 4.183 → 4.072 |
| `diamondChain(8)` | 67 | 565,283 | 565,646 | 565,283 | 565,646 | +363 | 0 | 9.439 → 13.599 |
| `diamondChain(9)` | 74 | 2,414,190 | 2,414,592 | 2,414,190 | 2,414,592 | +402 | 0 | 32.838 → 33.432 |
| `interlocked(1,2)` | 6 | 8 | 39 | 8 | 39 | +31 | 0 | 0.014 → 0.015 |
| `interlocked(2,3)` | 17 | 426 / 422 | 518 | 426 | 518 | +92 | 0 | 0.069 → 0.070 |
| `interlocked(2,2)` | 12 | 154 / 176 | 203 / 229 | 154 | 203 | +49 | −26 | 0.040 → 0.044 |
| `interlocked(3,4)` | 30 | 2,096 / 2,110 | 2,313 / 2,331 | 2,096 | 2,313 | +217 | −18 | 0.258 → 0.252 |
| `interlocked(3,3)` | 23 | 994 / 903 | 1,129 / 1,046 | 994 | 1,129 | +135 | +83 | 0.106 → 0.109 |
| `interlocked(4,5)` | 47 | 12,202 / 12,092 | 12,622 / 12,524 | 12,202 | 12,622 | +420 | +98 | 0.569 → 0.576 |
| `interlocked(4,4)` | 38 | 3,786 / 3,277 | 4,073 / 3,572 | 3,786 | 4,073 | +287 | +501 | 0.241 → 0.231 |
| `interlocked(5,6)` | 68 | 170,105 / 169,645 | 170,824 / 170,384 | 170,105 | 170,824 | +719 | +440 | 3.014 → 2.674 |
| `interlocked(5,5)` | 57 | 10,830 / 7,944 | 11,353 / 8,479 | 10,830 | 11,353 | +523 | +2,874 | 0.429 → 0.425 |
| `interlocked(6,7)` | 93 | 5,807,286 / 5,806,853 | 5,808,418 / 5,808,005 | 5,807,286 | 5,808,418 | +1,132 | +413 | 48.353 → 48.155 |
| `interlocked(6,6)` | 80 | 25,896 / 19,006 | 26,757 / 19,883 | 25,896 | 26,757 | +861 | +6,874 | 0.802 → 0.837 |
| `interlocked(7,7)` | 107 | 54,685 / 35,691 | 56,004 / 37,034 | 54,685 | 56,004 | +1,319 | +18,970 | 1.477 → 1.540 |
| `interlocked(8,8)` | 138 | 105,348 / 67,257 | 107,263 / 69,192 | 105,348 | 107,263 | +1,915 | +38,071 | 2.518 → 2.636 |
| `unrelated(32)`, independent forks | 162 | 640 | 1,408 | 640 | 1,408 | +768 | 0 | 0.345 → 0.344 |
| `unrelated(256)`, independent forks | 1,282 | 5,120 | 11,264 | 5,120 | 11,264 | +6,144 | 0 | 2.695 → 2.751 |
| 4 independent forks | 22 | 80 | 176 | 80 | 176 | +96 | 0 | 0.040 → 0.043 |
| derivation cycle | 4 | 4 | 4 | 4 | 4 | 0 | 0 | 0.036 → 0.035 |
| derivation with forks | 6 | 11 | 11 | 11 | 11 | 0 | 0 | 0.023 → 0.024 |
| two-record cycle + dangling reference | 6 | 8 | 39 | 8 | 39 | +31 | 0 | 0.019 → 0.020 |
| 1 independent fork | 7 | 20 | 44 | 20 | 44 | +24 | 0 | 0.024 → 0.026 |
| 600 generated lineage sets | 11,490 | 184,927 / 190,798 | 240,967 / 246,818 | 184,927 | 240,967 | +56,040 | −5,851 | 36.771 → 38.371 |
| 600 generated derivation sets | 9,258 | 60,870 | 60,870 | 60,870 | 60,870 | 0 | 0 | 23.749 → 24.353 |

R4's three boundary-test sets for search, explanation and single heads are `interlocked(2,3)`, `diamondChain(2)` and `interlocked(1,2)` (the two-record cycle) and are not listed twice. The 13.6 ms for `diamondChain(8)` on R5 is noise: the same set shuffled took 9.498 ms on R4 and 9.743 ms on R5.

What moves the counts:

- **F1** adds the grouping steps. For independent two-head forks the cost goes from 20 to 44 steps a fork (640 → 1,408 for 32 forks, 5,120 → 11,264 for 256), still exactly linear, and R4's existing test bounds of 50 steps a fork (1,600 and 12,800) still pass unchanged. A two-record cycle goes from 8 to 39. On the search-heavy cases the addition is small against the total: +363 on `diamondChain(8)`, +402 on `diamondChain(9)`, +1,132 on `interlocked(6,7)`. Over the 600 lineage parity sets it is +56,040 (184,927 → 240,967). Derivation costs do not move (60,870; 4; 11).
- **Item 5** changes nothing for input already in `revisionId` order: the "Order only" column equals R4 in builder order on every row. For shuffled input the cost becomes the sorted input's cost. R4's shuffled cost was sometimes lower and sometimes higher than its builder-order cost, so the change has both signs: `interlocked(8,8)` shuffled goes 67,257 → 105,348 with ordering alone and 69,192 → 107,263 once grouping is charged (+38,071); `interlocked(2,2)` shuffled goes 176 → 154 with ordering alone and 229 → 203 with both (−26); the shuffled lineage parity total goes 190,798 → 184,927 with ordering alone and 246,818 → 240,967 with both (−5,851).
- The two effects are not simply additive on shuffled input (`interlocked(8,8)`: +1,935 from F1, then +38,071 from ordering; ordering alone is +38,091), because the group walks depend on the order.

Order dependence across the 76 builder/shuffle pairs of the probe:

| Build | Pairs whose verdict or issue codes differ | Pairs whose steps, refusal point or charge sequence differ |
|---|---:|---:|
| R4 | 5 | 23 |
| F1 only | 2 | 19 |
| Order only | 0 | 0 |
| R5 | 0 | 0 |

### 5.3 Cases over the default limit

These are rejected with `validation-budget-exceeded` in R4 and in R5. The probe only sees where the refusal happened, so the write-up run also measured the complete cost by calling `checkLineage` directly with an uncapped counter, in builder order (which is `revisionId` order for these fixtures).

| Case (records) | R4 refused at | R5 refused at | R4 complete cost | R5 complete cost | F1 Δ |
|---|---:|---:|---:|---:|---:|
| `diamondChain(10)` (81) | 10,000,002 | 10,000,003 | 10,457,337 | 10,457,778 | +441 |
| `diamondChain(11)` (88) | 10,000,004 | 10,000,007 | 45,460,420 | 45,460,900 | +480 |
| `diamondChain(12)` (95) | 10,000,004 | 10,000,007 | 197,344,975 | 197,345,494 | +519 |
| `shortcut95` (95) | 10,000,012 | 10,000,008 | 98,680,933 | 98,681,457 | +524 |
| `interlocked(7,8)` (122) | 10,000,005 | 10,000,004 | 318,969,066 | 318,970,743 | +1,677 |
| `interlocked(8,9)` (155) | 10,000,007 | 10,000,005 | over 4,000,000,000 | over 4,000,000,000 | not measured |

"Refused at" is the running total the refused charge asked for, not a cost. The R5 complete costs equal those a predecessor reviewer measured on the first candidate, whose `lineage.ts` is byte-identical to R5's. `diamondChain(10)` already exceeded the default in R4 by 457,337 steps, so F1 did not push it over. Among all measured cases, none that R4 decides at the default is undecided in R5, and none that R4 leaves undecided is decided in R5. In both builds the `shortcut95` refusal is inside `cycleThrough`. In R4 the refusal point of an over-limit case depended on the input order (`diamondChain(10)`: 10,000,002 in builder order, 10,000,008 shuffled; four different totals over five orders of `shortcut95` in the requirements audit); in R5 it does not.

### 5.4 Explicit limits near R4's exact costs

74 of the probe's 152 rows use an explicit limit placed at, just below or just above R4's exact cost. Rows that end in exhaustion, of all 152: 45 in R4, 72 with F1 only, 48 with ordering only, 72 in R5 (10 of them are the default-limit rows of 5.3 in every build). The 27 rows that R4 decided and R5 exhausts are all explicit-limit rows whose limit is R4's cost or at most 5 steps above it. Eight of them were acceptances in R4:

| Set | Limit | R4 | R5 |
|---|---:|---|---|
| 4 independent forks, 22 records, both orders | 80 and 81 | accepted, 80 steps | `validation-budget-exceeded` (needs 176) |
| 1 fork, 7 records, both orders | 20 and 21 | accepted, 20 steps | `validation-budget-exceeded` (needs 44) |

The other 19 were rejections in R4 with `lineage-cycle` findings (four of them with a `dangling-reference` as well) and are now rejections as undecided. Every exhausted row in every build is `valid: false`; no row goes from rejected to accepted. This is the fail-closed cost of charging grouping: a caller who set `workLimit` by hand to R4's exact cost has to raise it. The default was not raised.

### 5.5 Timings

| Sum of the 152 row medians, ms | R4 | F1 only | Order only | R5 |
|---|---:|---:|---:|---:|
| Write-up run | 1,475.184 | 1,523.609 | 1,477.957 | 1,490.527 |
| Repair worker (`delivery/measurements/`) | 2,510.182 | 2,480.477 | 2,423.265 | 2,490.532 |
| Package audit | 6,236.559 | 6,094.888 | 5,985.851 | 6,035.841 |

Within one run the four builds are within about 4% of each other, and their order changes from machine to machine. These numbers show no speed-up and no slow-down; they show that charging grouping and sorting the records did not change run time by an amount these runs can resolve. Per-case medians are in the last column of 5.2. `shortcut95` at the default limit took 174.6 ms on R4 and 176.7 ms on R5 (191.9 and 194.7 ms reversed) in the write-up run, with a builder that adds one source record instead of the test's two.

Sorting is not counted in steps. The requirements audit measured 2,000 records that all share one `revisionId`: 1 ms on R4 and 5 ms on R5 with descriptions of about 100 characters, 22 ms and 58 ms with about 10,000 characters (finding L2).

## 6. Independent review of the final code

### 6.1 Who reviewed what

Three workers, none of whom wrote the code and each in its own session, reviewed commit `e8292f4` from the pinned package (goal commit `f0d995a`). Each first checked the bundle's tip, tree and sole parent and the file hashes, changed nothing in the release, and built its own harnesses.

| Audit | Aspect | Verdict |
|---|---|---|
| requirements | Items 1–5, the default, scope and preserved algorithms | Pass on all five items. No high or medium finding. Two low, three notes. |
| repairs | Whether the three medium findings on the first candidate are closed, and whether anything else moved | Pass with findings. All three closed. One new low finding (R-1). Earlier low findings retained. |
| package | Checksums, bundle, history, patch, strict checks, test names, digests, probe, the claims of `delivery/REPORT.md` | Pass. No high, medium or low finding. Four notes. |

### 6.2 Verdict by item (requirements audit)

| Item | Verdict | Evidence the reviewer produced |
|---|---|---|
| 1. Grouping spends the shared budget; union by size; fails closed | Pass | Swept every limit from 1 to cost − 1 on three sets and attributed each refusal by stack. An acyclic set costs 9 steps in R4 and 36 in R5; limits 9–35 now reject where R4 accepted, and no search or explanation runs. A ring of six forks: 1,809 → 1,978. A fork with parents outside cycles: 97 → 167. Every limit below cost gave `valid: false` with exactly one `validation-budget-exceeded`. Removing any one of the 11 grouping charges fails the suite (11 of 11), as do attaching the larger group under the smaller, ignoring size, and dropping path compression. Map and Set operations per counted step stayed flat (1.78–2.50) at n = 256, 1,024 and 4,096 for four shapes: no growing uncounted grouping work found. |
| 2. `shortcut95` exhausts inside `cycleThrough` | Pass | The refused charge has `cycleThrough` on its stack in the committed order, the reverse and three shuffles; R5 stops at 10,000,008 requested steps in all five. The public result is one root `validation-budget-exceeded`. |
| 3. Omitted and `undefined` `workLimit` | Pass | Omitted options, `{}`, `{ workLimit: undefined }` and `{ workLimit: 10000000 }` gave deep-equal results from `validateRecordSet` and matching values or errors from `parseRecordSet`, on an accepted set and on `shortcut95`. `0`, `-1`, `1.5`, `NaN`, `Infinity`, `"9"` and `null` each threw `RangeError`. Guide and interface comment both state the rule. |
| 4. Mixed rollback | Pass | Own fixture with a derivation cycle, `diamondChain(3)`, a duplicate revision, a dangling reference, a wrong-kind reference and a predecessor cycle. Every limit from 1 to 1,479 in four caller orders (5,916 runs; 12 stopped in derivation, 5,904 in lineage) gave `duplicate-id, dangling-reference, wrong-kind, validation-budget-exceeded, predecessor-cycle ×2`. No cycle finding of either checker survived, and each kept finding equalled the decided run's. Mutants that kept partial findings, dropped all findings or omitted the budget issue were caught by the suite. |
| 5. Order independence, caller paths | Pass | Both 600-set parity fixtures against their reverse and four shuffles (6,000 comparisons): verdict, ordered keywords and steps identical, paths resolve in the caller's array. 30 budget fixtures × (reverse + 3 shuffles), exhausted cases included: no difference. Own fuzzer, 12,000 sets × 5 reorderings: 0 differences in 60,000 permutations, including 2,920 sets with invalid members, 6,963 with colliding revision ids, 12,067 inserted copies with rearranged property layout and 1,090 that exhausted a small limit. As an oracle, R4 run on the reviewer's own sorted input gave the same verdict, ordered codes, messages, parameters and nested paths as R5 on unsorted input for 6,703 sets. |
| Default, algorithms, scope | Pass | `budget.ts` and `derivation.ts` unchanged; the `lineage.ts` hunks cover only `unionOf`, `cyclicGroups` and one call. |

### 6.3 Closure of the earlier medium findings (repairs audit)

| Earlier finding | State on `e8292f4` | Evidence |
|---|---|---|
| budget F-1: grouping charges not protected by tests | Closed | 23 behaviour-changing edits to `lineage.ts` (11 charge deletions, 5 partial omissions, 7 size or compression changes) are all caught by the exact-cost test; 22 of them only by that test. Costs 39 / 626 / 167 confirmed by bisection through the public validator (R4: 8 / 335 / 97). |
| callers F1 = order O2: equal content, different property order | Closed | 1,200 tie comparisons and 10,800 crafted comparisons on the unsorted code sequence: 638 and 634 differences on the first candidate, 0 on R5. 959,600 comparisons on generated parity sets: 0. All permutations of four tie sets: one sequence each. Removing the layout comparison brings the defect back and fails `test/canonical-order-ties.test.mjs`. |
| order O1: issues of invalid records followed caller order | Closed in the code | Five invalid sets in every permutation (up to 240 calls each): one sequence each on R5 against 2 to 24 on the first candidate; each record's issues contiguous and equal to that record's own validation. The regression test is weaker than the guarantee: finding R-1. |
| Documentation of determinism, uncounted preparation, `undefined`, `shortcut95` provenance | Restored or added | `docs/contracts/records.md:269–293`, `record-set.ts:116` and `137–138`, test comment at lines 499–503. |
| Charges and algorithms | Unmoved by the repairs | `lineage.ts` is byte-identical to the first candidate's. The full charge sequence is identical between the candidate and R5 on 1,247 fixtures. No verdict changed between R4, the candidate and R5 on 1,249 fixtures in original order at the default. |

### 6.4 Open findings on the final commit

No finding lets an exhausted or invalid set be accepted.

| ID | Severity | Finding | State |
|---|---|---|---|
| R-1 (repairs) | Low | The O1 regression test (`test/canonical-relationships.test.mjs:152–177`) uses invalid records with one issue each. Two wrong edits to `record-set.ts` pass the whole suite: sorting the flattened issues by keyword (line 165), which breaks validator order inside a record, and using only the first keyword as the sort key (line 157), which makes the order depend on the caller again. The shipped behaviour is correct; a later regression could go unnoticed. | Open. A test body that fails on both edits is below. |
| L1 (requirements) = callers F4 | Low | With a duplicated `revisionId`, `predecessor-cycle` can be reported on a record that has no `previousRevisionId` (`record-set.ts:367–374`). Example `[A→B, B→A, A′]` where A′ reuses A's revision id: `duplicate-id /2/revisionId`, then `predecessor-cycle` at `/0`, `/2` and `/1`. If A′ sorts before A by content, only `duplicate-id` is reported and the real cycle is not named; in R4 caller order decided this. The set is always rejected, and R5 is consistent across orders. | Open. Predates R5; changing it was outside the listed fixes. Reproduced in the write-up run. |
| L2 (requirements) = order N2 | Low | Sorting and its content and layout keys are not counted in steps and are superlinear (timings in 5.5). The step limit is not a time or memory bound. | Open, documented in the guide. Callers of untrusted input need their own size limit. |
| callers F2 | Low | The second `unionOf` call, for single-head groups, is also charged: 4 of the 39 steps of a two-record cycle. Limit 35 rejects that set as undecided where grouping alone would fit. | Open by decision: the work is real, fails closed, and the exact-cost test pins it. |
| `exactOptionalPropertyTypes` | Low (its first reviewer called it a note) | See 3.3. | Open. Predates R5. Neither guide nor comment mentions it. |
| N1 = order N1 | Note | Two copies identical in content and layout: `duplicate-id` names the later array position, so reversing the array names the other object. Verdict, codes, parameters and steps are equal; JSON gives the copies no identity. | Open. |
| N2 | Note | Removing the content key from the sort passes the four affected test files. The layout key alone is still a total order, so order independence is not at risk. | Open test gap. |
| N3 | Note | The shared permutation helper (`test/canonical-lineage-budget.test.mjs:289`) sorts keywords before comparing. The ordered sequence is checked by the two dedicated `record set:` tests and by the original-order parity digests. | Open test gap. |
| P-N1 (package) | Note | `delivery/REPORT.md` says original-order default results equal R4, which is true, but not that shuffled-input results change (3.7). | Stated here. |
| P-N2 (package) | Note | Eight tight-limit acceptances become exhaustion (5.4). | Stated here. Expected cost of item 1. |
| P-N3 (package) | Note | Some figures in `delivery/REPORT.md` and `delivery/REVIEW.md` (1,274 set pairs, 360 multi-error cases, 120 permutations) come from scratch scripts that are not delivered and were not reproduced. | Open. This report does not rely on them. |
| P-N4 (package) | Note | `overlay/` and `candidate/` in the goal repository differ from the release. | Import only the bundle (2.1). |

Test body proposed by the repairs audit for R-1. It was run in scratch only and is not in the commit. It passes on R5 and fails on both edits and on a build without the block sort:

```js
const two = { ...sample("model"), name: 42, zzz: 1 };
const one = { ...sample("model"), modelId: id("model", 6), revisionId: id("revision", 6), zzz: 1 };
const nested = structuredClone(sample("artifact"));
delete nested.fingerprints[0].digest;
for (const records of [[two, one, nested], [nested, one, two]]) {
  assert.deepEqual(validateRecordSet(records).errors.map(({ keyword }) => keyword),
    ["additionalProperties", "additionalProperties", "type", "required", "const", "oneOf"]);
}
```

### 6.5 How the commit got here

The first integrated candidate was commit `0bc39f0d18465e90c2739d388eb79d81f211bcc0` (794 tests). Five independent reviews of it are kept verbatim in `delivery/reviews/predecessor/`. Two of them failed item 5 and one found a test gap in item 1:

| Review | Result on `0bc39f0` | Disposition in `e8292f4` |
|---|---|---|
| findings | Pass. L1 low: the guide lost R4's "same result on every machine" sentence. N1 note: invalid records' issues follow caller order. | Sentence restored. N1 fixed with order O1. |
| budget | Items 1, 2, 4 pass. F-1 medium: 10 of 11 added grouping charges, join by size and path compression could be deleted with every test passing. F-2 low: guide no longer said preparation is uncounted. F-3 note: `shortcut95` provenance only in the report. | Exact-cost test added. Guide and comment restored. Provenance stated in the test. |
| callers | Fail on item 5. F1 medium: two records with equal content and different property order gave two issue-code sequences (12 of 24 permutations; also in R4). F2, F3, F4 low. Note on `exactOptionalPropertyTypes`. | Layout tie-break added with a test. F3 documented. F2, F4 and the note open (6.4). |
| order | Fail on item 5. O1 medium: issues of individually invalid records in caller order. O2 medium: same defect as callers F1. N1, N2 notes. No verdict or step-count difference in 995,030 order and limit comparisons. | Invalid records' issue blocks sorted by keyword sequence, with a test. N1, N2 open. |
| package | Pass, no finding. | Package rebuilt for the new commit and audited again. |

A repair worker then rebuilt one commit directly on R4 from the candidate and the reviewers' fixes, added three tests (794 → 797) and remeasured the four builds: every non-timing field of all 608 probe rows equals the candidate's, so the repairs moved no step count. The three audits of section 6.1 reviewed that commit.

### 6.6 Limits of the reviews

- Coverage is finite: fixed fixtures, the 1,200 parity sets, generated small graphs and mutants. It is not a proof.
- Inputs were plain JSON values. Getters, proxies, `toJSON` and cyclic objects were not tested.
- Platforms: Linux x64 and macOS arm64, Node 24.21.0 only. Cross-machine determinism was judged by reading the code: integer counters, UTF-16 comparison, no clock or locale use.
- The lineage and derivation algorithms themselves were tested only for agreement with R4, since changing them was out of scope.
- Limits close to the cost of the large fixtures under random orders were not swept; those fixtures ran at the default.
- The scaling of the uncounted sort on large hostile inputs was measured at one size only (5.5).
- Each audit reported its own failed helper runs (wrong paths, a harness assertion of its own, a reinstall that emptied a scratch `node_modules`). None came from the release, and the figures above are from completed runs.

## 7. Limits of this delivery

- **F1, F2, F3 as defined by the goal text.** `delivery/REVIEW.md` of goal-3863 was not in the pinned tree and was never handed to this goal. The findings were taken from the goal's own wording.
- **`shortcut95` is a reconstruction** (3.2). It does what F2 describes: it exhausts the default inside `cycleThrough`. Whether it is the same graph as the R4 review's cannot be checked.
- **What the budget bounds.** Steps bound the cycle checks, now including grouping. Schema validation, the canonical sort and other linear preparation (`currentClaims`, the option graph, the explanation edge index) are not counted, as the guide says. The limit is not a bound on time or memory.
- **Order independence** covers verdict, ordered issue codes and step count. For two copies identical in content and layout, which copy a path names follows the caller's position.
- **Timings** are local and noisy. No speed-up is claimed.
- **Not in the package:** the three final audit texts, and the test proposed for R-1. The package was not rebuilt after the final audits, so the bundle and patch are exactly the ones the audits pinned.
- **Process.** A planned review batch and a final packaging step were refused by the plane and never ran; the final audits were run as a separate batch against the pinned package instead. That is why the audit texts sit beside the package and not in it.
- **No hosted CI, no push, no PR, no merge.** The owner imports `delivery/tessera-r5.bundle`.

## 8. Results this report rests on

Trunk: `https://github.com/identity-md-launches/goal-3872-tessera-job-2.git` at `f0d995a2cf26d00a0047166879e5445f1fa98883`.

| Result | What it gave | SHA-256 of the result |
|---|---|---|
| `r5-components/baseline` | R4 baseline, the probe | `46650fb72fec85a74b6a10e0550ee6d62d2fca3de740746f64a2296fafcc9a7f` |
| `r5-components/grouping` | Item 1 source and test, charge units, 74-record witness | `e8360b1376058a25e5a45f5788fc066b4f959994854a10e94a4e0f38c5e22547` |
| `r5-components/shortcut95` | Item 2 fixture and test, provenance | `64e7946ba554073b74a6071c9a57114d33c1840af66fa09a7a127f39f0928242` |
| `r5-components/options` | Item 3 guide text and test | `191352b03cce8e031e18a28df6ea16e8ec78ee6b58faf72705eeef1992d32f87` |
| `r5-components/mixed` | Item 4 test | `85fc700c736590cdd68763d8671e9aed956ced1f68db5b1468bdab7a641430ca` |
| `r5-components/canonical` | Item 5 source | `64cd3fd81b28bded8a0dd19853b1e14bceb673ef835d9bca91de3b1617e3896e` |
| `r5-components/permutations` | Item 5 tests | `21c4a46d763719191fe512e7074844b3e54d13a63a9ba9c8f9f7f9f30cf1b8a6` |
| `r5-integrate/candidate` | First candidate `0bc39f0` | `011064e7765ed8a3d9e6d5323ece5b693619919b6e722023d1b8b1443c7b7f0d` |
| `r5-review/findings`, `callers`, `order`, `budget`, `package` | Five reviews of `0bc39f0` | `d2b709c5…7d8ff`, `6ed62311…fae54`, `3bf7c89f…c47fca`, `110d3efe…57b2c`, `d98bbb68…a9af6` |
| `r5-repair/replacement` | The R5 commit and `delivery/` | `59560e51a809076aca9c4e09450a7efa8f6484f1a6f7cdbeffab9f090f1db63c` |
| `r5-pin-initial/release`, `r5-pin-confirm/release` | Pin of the package: goal commit, Tessera commit, tree, parent, 15 file hashes | `d9a5fd21b5525790369778af1cf3474b9650d4607ef9114b198c3ad41026eb0a`, `36d284c4afdfa919eb92fbd58a4c1668d29d7a4c442d3332239e9f62197f86f6` |
| `r5-audit-final/requirements` | Final audit of items 1–5 | `14eef3fae28a142abff28130fbb331bccd5d143cc1224a9afdb5cca79eef441d` |
| `r5-audit-final/repairs` | Final audit of the repairs | `15e93d4f41fbe6779bedde88f0de8f3a292000827b2acf9b5e7ebdde0eaedcc8` |
| `r5-audit-final/package` | Final audit of the package | `dddfb18178dc7506d87a239cc80c64cd89dad3e7c5389209cc087361929eb9b1` |

The goal used 19 of its 50 items in 7 batches. Checked again while writing this report, not taken from any result: the upstream branch SHA, the 14 checksums, the bundle, the sole parent and commit count, the patch tree, both strict checks, the test-name and digest comparison, the four-build probe (608 rows), the complete costs of 5.3, and a short script from the requirements audit that exercises items 1–5 and finding L1 (exit 0).
