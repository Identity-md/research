# Tessera Job 2 R4 — Bounded Lineage Validation: delivery report

**Status: delivered, with three minor review findings left open.**
One commit on top of R3 puts a deterministic work budget on the derivation and lineage cycle checks. A set that needs more work than the budget is rejected with the single issue `validation-budget-exceeded`. The strict check passes with all 756 R3 tests unchanged plus 9 new ones. Three reviewers who did not write the code passed it on items 1–7 with no blocking finding.

Four things to know before importing:

- **The original 95-record input from the R3 review was not available.** Every "95-record" figure below comes from two reconstructions of the described shape (12 diamonds closed by a two-edge cycle). They cannot be compared directly with the reported 14.4 s.
- **R4 stops the costly cases; it does not decide them faster.** At the default limit both reconstructions are now rejected as undecided, where R3 answered `lineage-cycle` after 1.7 to 19 s or more.
- **Some sets R3 decided quickly are also undecided at the default limit.** The smallest found is an 81-record diamond chain that R3 decides in about 0.13 s. One of them (a 5,702-record derivation ring) is a set R3 accepts. See Limits.
- **The three minor review findings are not fixed in the commit.** The commit was kept byte-for-byte as reviewed, so the reviews apply to the exact final code.

No hosted CI ran and none is claimed. Nothing was pushed, opened or merged on `khaed1/Tessera`.

## What to import

The five files are in the goal's delivery repository, pinned at commit `da5f7b261408f80069d75636bcd07424713f4c52`:

https://github.com/identity-md-launches/goal-3863-tessera-job-2/tree/da5f7b261408f80069d75636bcd07424713f4c52/delivery

| File | Bytes | SHA-256 |
|---|---:|---|
| `tessera-job2-r4.bundle` | 6,035,362 | `89359bf3e331c780e222efef1b99a08c229efec776b77f4faefd1643e87f4fba` |
| `tessera-job2-r4.patch` | 37,556 | `799c633bf7c69a388e1ce9b2ef247cbcc563220bf2615579447093c06823be6f` |
| `REVIEW.md` | 6,119 | `ee75ca9d0719a89f74c9ca274df5e92d14ecc0332a811bd8359a3e92076af6d8` |
| `REPORT.md` | 5,827 | `948f5d05e92749f0750a2c440cf37fc3f19640176a5d8b3a4d9ddbcbe505048d` |
| `SHA256SUMS` | 329 | `c625d2e4b6d3dc61b1879b85c4aa922f7fa7e244085f311119fb3f5050903625` |

`SHA256SUMS` lists the other four files. `REPORT.md` there is the packager's report; this write-up repeats its content and adds a third run of the checks.

```sh
sha256sum -c SHA256SUMS
git bundle verify tessera-job2-r4.bundle     # complete history; refs HEAD and refs/heads/tessera-job2-r4
# into an existing Tessera clone:
git fetch /path/to/tessera-job2-r4.bundle tessera-job2-r4:tessera-job2-r4
# or replay the patch on the base:
git checkout -b tessera-job2-r4 6c15f1dc58863a3d0f23cb5351c3655adc7ab255
git -c user.name='IdentityMD contributor' -c user.email='contributor@identitymd.invalid' \
  am --committer-date-is-author-date tessera-job2-r4.patch
```

## The commit

- **Base confirmed:** `feature/job2-r3-hardening` on `khaed1/Tessera` is at `6c15f1dc58863a3d0f23cb5351c3655adc7ab255`, and its parent is `e78a901004b14c17735dd1d5e505d7451b4ef8af` (checked again on 2026-12-24 for this write-up).
- **New commit:** `727cfa9f8dcdfe867a2a42dcb6cf98b2f423d98f`, subject "Job 2 R4: bound lineage validation work", tree `6cb89afa2886e77d010439c67914d6f9a769a587`. Its only parent is `6c15f1d`. The bundle holds 308 commits, one more than the base.
- **Bundle:** `git bundle verify` in an empty repository reports a complete history. A clone from the bundle alone passes `git fsck --full`, with a clean checkout at `727cfa9`.
- **Patch:** replaying it on a fresh clone of the base with the command above gives the same commit ID and tree. It is byte-identical to `candidates/d/r4.patch` in the delivery repository.

I repeated each of these checks for this write-up; the packager (`r4-delivery-ep4/package-d`) had reported the same results.

## Changed files

Seven files, +320/−38. No existing test, schema, fixture or identity code changed, so there is no changed test to justify.

| File | + | − | What changed |
|---|---:|---:|---|
| `src/contracts/canonical/budget.ts` (new) | 17 | 0 | `DEFAULT_WORK_LIMIT`, the step counter, the limit check |
| `src/contracts/canonical/lineage.ts` | 50 | 26 | Steps charged in the component search, fork ordering, conflict search and `cycleThrough` |
| `src/contracts/canonical/derivation.ts` | 13 | 6 | Steps charged in `closingEdges` and `resolve`, which lineage shares |
| `src/contracts/canonical/record-set.ts` | 24 | 5 | `workLimit` option; one counter for both checks; exhaustion handling |
| `src/contracts/canonical/index.ts` | 2 | 0 | Exports `DEFAULT_WORK_LIMIT` and `RecordSetOptions` |
| `docs/contracts/records.md` | 22 | 1 | The new issue code, the limit, and what callers should do |
| `test/canonical-lineage-budget.test.mjs` (new) | 192 | 0 | 9 tests |

R3's algorithms are unchanged. The commit adds counting to them and nothing else.

## The budget

**Default: 10,000,000 steps** (`DEFAULT_WORK_LIMIT`) per `validateRecordSet` or `parseRecordSet` call, shared by the derivation and lineage checks.

- **What a step is:** one graph vertex, edge, choice or conflict visited. The search, the shared `resolve` and `closingEdges`, and the `cycleThrough` explanation all spend from the same counter. No clock is read.
- **May callers change it:** yes. Pass `{ workLimit }` to either function. It must be a positive safe integer; anything else throws `RangeError`. It cannot be switched off, and the docs say never to take it from the input.
- **On exhaustion:** the result is invalid and `parseRecordSet` throws. One `validation-budget-exceeded` issue at the root path, with the limit in `params`, replaces any `derivation-cycle` and `lineage-cycle` findings. Other findings, such as `dangling-reference`, stay.
- **What callers should do:** reject untrusted input that gets this issue. It means "too costly to decide" and proves neither a cycle nor its absence. A trusted caller may retry with a higher limit.
- **Agreement:** parties who must reach the same result need the same limit and the same record order, because order changes the step count.

**Why 10,000,000.** The number is a judgment from measurements, not a derived bound. Four independent implementations were built, with limits of 1, 5, 10 and 20 million steps. Ten million spends at most about 0.1 to 0.8 s before giving up on the machines used, and lands here:

- 256 unrelated lineage forks need 5,120 steps, about 0.05% of the limit.
- The 7-fork, 6-head interlock (93 records) needs 5,807,286 steps and is decided.
- The next interlock up (8 forks, 7 heads) needs 318,969,066 steps and is cut off; R3 took 1.9 to 6.9 s on it.
- The slowest exhaustion anyone measured was 0.82 s.

The 1 and 5 million limits left more quick sets undecided, including that 7-fork interlock. The 20 million candidate decided a little more (the 10- and 11-diamond chains), but its limit was fixed, it discarded unrelated findings on exhaustion, and its slowest exhaustion was 0.94 s. A boundary this close to useful sets is the reason the limit is settable.

## Timings for the regression cases

All times are single local observations in milliseconds and vary with the machine. They never affect a verdict. The table gives three runs of the same probe (`reviews/ep3/d-3/probe.mjs` in the delivery repository), each on a different machine: reviewer d-3, the packager, and my run for this write-up. Each case runs in a fresh process.

| Case | Records | R3 verdict | R4 verdict (default) | R3 ms: d-3 / packager / write-up | R4 ms: d-3 / packager / write-up |
|---|---:|---|---|---|---|
| 95 records, explanation-heavy ("shortcut95") | 95 | `lineage-cycle` (1) | budget exceeded | 19,327.5 / over 30,000 (stopped) / 11,140.4 | 374.4 / 762.3 / 187.0 |
| 95 records, test fixture ("diamond95") | 95 | `lineage-cycle` (2) | budget exceeded | 3,219.3 / 6,265.1 / 1,665.1 | 226.2 / 523.4 / 109.1 |
| Interlocked, 5 forks × 4 heads | 47 | `lineage-cycle` (16) | same as R3 | 5.1 / 44.9 / 3.2 | 4.2 / 47.7 / 3.0 |
| Interlocked, 6 forks × 5 heads | 68 | `lineage-cycle` (25) | same as R3 | 20.2 / 26.8 / 10.4 | 21.0 / 90.8 / 8.4 |
| Interlocked, 7 forks × 6 heads | 93 | `lineage-cycle` (36) | same as R3 | 141.3 / 302.2 / 76.8 | 193.6 / 304.0 / 64.1 |
| Interlocked, 8 forks × 7 heads | 122 | `lineage-cycle` (49) | budget exceeded | 3,334.5 / 6,930.8 / 1,948.3 | 169.0 / 400.8 / 103.0 |
| Interlocked, 9 forks × 8 heads | 155 | none (stopped at 5,000) | budget exceeded | over 5,000 in all three | 187.7 / 381.2 / 80.3 |
| 256 unrelated forks | 1,282 | valid | valid | 24.4 / 29.3 / 8.6 | 28.8 / 33.1 / 9.4 |
| One fork at `workLimit: 1` | 7 | valid | budget exceeded | 0.6 / 0.5 / 0.2 | 0.5 / 0.7 / 0.3 |

Where the budget ran out, identical on all three machines:

- shortcut95 crosses at step 10,000,001 inside `cycleThrough`, the explanation step.
- diamond95 crosses at step 10,000,004 in the conflict search.
- 256 unrelated forks finish in 5,120 steps.

My own second probe counted the steps each set needs and compared full results. In every case R4 at the largest allowed limit returned exactly R3's result, and R4 at the default limit was either identical to R3 or the single budget issue.

| Case | Records | Steps to decide | R3 | R4 at default | R3 ms | R4 ms |
|---|---:|---:|---|---|---:|---:|
| Diamond chain, 8 | 67 | 565,283 | `lineage-cycle` | same | 18.3 | 18.9 |
| Diamond chain, 9 | 74 | 2,414,190 | `lineage-cycle` | same | 42.0 | 53.4 |
| Diamond chain, 10 | 81 | 10,457,337 | `lineage-cycle` | budget exceeded | 127.9 | 143.9 |
| Diamond chain, 12 (diamond95) | 95 | 197,344,975 | `lineage-cycle` | budget exceeded | 2,299.1 | 129.4 |
| shortcut95 | 95 | 620,182,598 | `lineage-cycle` | budget exceeded | 10,265.8 | 199.0 |
| Interlocked, 7 forks × 6 heads | 93 | 5,807,286 | `lineage-cycle` | same | 53.3 | 56.3 |
| Interlocked, 8 forks × 7 heads | 122 | 318,969,066 | `lineage-cycle` | budget exceeded | 2,228.5 | 86.1 |
| 256 unrelated lineage forks | 1,282 | 5,120 | valid | valid | 6.7 | 5.6 |
| 2,000 unrelated lineage forks | 10,002 | 40,000 | valid | valid | 39.8 | 30.8 |
| 20,000-edge single-head chain | 40,003 | 40,001 | valid | valid | 126.4 | 85.3 |
| 256 unrelated derivation forks | 1,026 | 329,216 | `derivation-cycle` | same | 24.0 | 23.6 |
| 1,400 unrelated derivation forks | 5,602 | 9,808,400 | `derivation-cycle` | same | 511.1 | 518.7 |
| 1,500 unrelated derivation forks | 6,002 | 11,259,000 | `derivation-cycle` | budget exceeded | 661.2 | 594.3 |
| Derivation ring of 1,700, each with an empty alternative | 5,102 | 8,673,400 | valid | valid | 361.1 | 373.3 |
| Derivation ring of 1,900, same shape | 5,702 | 10,833,800 | valid | budget exceeded | 447.0 | 433.2 |

Deciding the two 95-record sets with a raised limit took about as long as R3 (2.4 s and 11.6 s here), as expected from a change that only counts.

## Strict check results

Command: `TESSERA_STRICT_RUNTIME=1 npm run check`, with Node v24.21.0 and npm 11.19.0 (each download verified against its publisher's checksum) and the repository's vendored dependencies.

| Tree | Exit | Tests | Pass | Fail | Skipped | Todo | Final line |
|---|---:|---:|---:|---:|---:|---:|---|
| Untouched R3 (`6c15f1d`) | 0 | 756 | 756 | 0 | 0 | 0 | `[check] OK: 756 tests passed (756 pass, 0 skipped, 0 todo) in 22 suite(s)` |
| R4, clone of the bundle (`727cfa9`) | 0 | 765 | 765 | 0 | 0 | 0 | `[check] OK: 765 tests passed (765 pass, 0 skipped, 0 todo) in 23 suite(s)` |

These two lines were produced five times, each on a separate checkout: by reviewers d-1, d-2 and d-3, by the packager, and by me for this write-up. These are local runs only.

The nine new tests, by the regression case that item 7 asks for:

| Item 7 asks for | Test in `test/canonical-lineage-budget.test.mjs` |
|---|---|
| The reported 95-record case | "the 95-record diamond chain is undecided by default, not cyclic" (reconstruction; asserts 95 records, the single budget issue, and a repeatable result) |
| Increasing interlocked forks | "R3 parity: increasing interlocked forks within budget" (1 to 6 heads, plus satisfiable controls) and "densely interlocked forks run out in the search, and unrelated forks do not" |
| 256 unrelated forks | "R3 parity: 256 unrelated forks", and the linearity assertion: 256 forks decided within 12,800 steps |
| Budget exhaustion | "exhaustion at any point gives one issue and never accepts" (every limit from 1 up on six sets), "exhaustion replaces cycle findings only", "callers may change the limit but not remove it" |
| Verdict parity with R3 | The four "R3 parity" tests, including 600 generated lineage sets and 600 generated derivation sets compared by digest |

The parity expectations are recorded values. I ran the four "R3 parity" tests against the untouched R3 build and all four passed, so the recorded values are R3's.

## Independent review against items 1–7

Three reviewers, none of whom wrote the code, each reviewed commit `727cfa9` alone on a separate checkout, with a probe of their own: d-1 (parity), d-2 (cost per step) and d-3 (failing closed, docs and tests). Their full reviews, verdicts and probes are in `reviews/ep3/d-1`, `d-2` and `d-3` of the delivery repository, and `delivery/REVIEW.md` combines them. The commit has not changed since.

**All three passed all seven items. Blocking findings: none.**

| Item | Verdict | Main evidence |
|---|---|---|
| 1. Steps, never time | Pass ×3 | Integer counter created per call (`budget.ts`), shared by both checks. No clock or randomness on the path. Repeated calls agree. Step counts matched across machines: 5,807,286 and 5,120 in d-2's run and mine; the boundary limits below in d-1's, d-3's, the packager's and mine. |
| 2. Never accept on exhaustion | Pass ×3 | Only the budget error is caught, and it always yields an invalid result. One valid fork is rejected at limit 19 and accepted at 20; two forks at 39 and 40. Fourteen invalid limit values throw. |
| 3. One stable, distinct code | Pass ×3 | Exactly one root `validation-budget-exceeded` with `params.limit`. In a mixed set (derivation loop decided at 4 steps, lineage loop at 8), limits 1–11 give the budget issue plus the unrelated `dangling-reference` and `predecessor-cycle` findings; limit 12 gives R3's full result. |
| 4. R3 verdicts kept within budget | Pass ×3, on samples | Full results compared with a built R3: 1,500 sets (d-1), 1,604 (d-2), 1,000 (d-3). Zero mismatches. At a limit of 1,000,000,000, d-2 got R3's exact two issues on diamond95. |
| 5. Unrelated forks fast; explanation bounded | Pass ×3, one caveat | 256 unrelated forks: 5,120 steps. shortcut95 runs out inside `cycleThrough`; diamond95 in the search. Caveat: finding F1. |
| 6. Documentation | Pass ×3 | `docs/contracts/records.md` lines 250 and 267–284: default, how to change it, reject untrusted input, not proof of a cycle. Caveat: finding F3. |
| 7. Regression tests | Pass ×3 | All five families are present; the 756 R3 tests are untouched. Caveat: finding F2. |

**Findings, all minor, all still open:**

- **F1 (d-2): some grouping work is not charged.** In `lineage.ts` 127–156 the projection of components and the `groupOf` walks spend no steps, and the union-find has path compression without union by rank. This runs once per source scope, outside the exponential loops, and no reviewer found an input where it dominates. The docs' phrase "beyond linear preparation" is therefore stronger than what is proven.
- **F2 (d-3): no committed test pins the explanation bound.** The committed 95-record fixture runs out in the search, before `cycleThrough`. Removing the charges in `cycleThrough` would not fail the suite. The reviewer's shortcut95 fixture does exercise that path, but it lives in the delivery repository's probe, not in Tessera's tests.
- **F3 (d-3): one undocumented default.** `{ workLimit: undefined }` selects the default, while the docs say any value other than a positive safe integer throws.
- **Suggestion (d-1, d-3):** add the mixed-set case from item 3 as a test, to pin that an already-found `derivation-cycle` is withdrawn when lineage then runs out.

My own checks for this write-up agree with the reviewers and found no further defect. I orchestrated the work rather than reviewing independently, so they are supporting evidence only. I reran d-3's probe: 1,000 of 1,000 sampled sets matched R3, and the first deciding limits were the same (4, 8, 12, 20, 426, 521 and 11 steps).

## Limits

- **The 95-record fixture is a reconstruction.** Two were used because the described shape can be read two ways; only one of them spends most of its time in `cycleThrough`, as the R3 review described.
- **Parity is sampled, not proven.** About 4,100 generated sets across three reviewers, plus the fixtures above.
- **R3-decidable sets can be undecided at the default.** From the second table: a 10-diamond chain (81 records, 0.13 s on R3), 1,500 unrelated derivation forks (0.66 s on R3) and a valid 1,900-artifact derivation ring (0.45 s on R3). A caller who needs these decided must raise `workLimit`.
- **Unrelated derivation forks are not linear.** R3's derivation check replays the source's whole graph once per fork, so F such forks cost about 5·F² steps. 256 forks are well inside the budget; about 1,400 reach it. The linear guarantee holds for lineage forks.
- **An exhausted budget hides cycle findings already made.** If the derivation check proved a cycle and the lineage check then ran out, the result says "undecided". The set is still rejected, and the docs state this.
- **The budget bounds counted graph work only.** Schema checks, claim projection, input size, identifier length, memory and total time are not capped. Callers still need an input-size limit of their own.
- **Step counts are part of the behaviour.** Any later change to what is charged, including a fix for F1, moves which sets fall just over the limit. Parties who must agree need the same code version as well as the same limit and record order. Fixing F1 is best done before anyone pins a limit.
- **`options` must be an object or omitted.** `validateRecordSet(set, null)` throws `TypeError`.
- **Open findings F1–F3 and the suggested test** would each be a few lines, but they change the reviewed commit and were left for a follow-up.
- **No hosted CI ran.** Nothing was pushed, no PR was opened and nothing was merged on `khaed1/Tessera`; the owner imports the bundle.

## How this was produced

Thirteen work items in three waves, all merged into the delivery repository (trunk `da5f7b261408f80069d75636bcd07424713f4c52`):

| Wave | Items | Result |
|---|---|---|
| `r4-candidates` | a, b, c, d, e | Four independent implementations as patches (`candidates/b`–`e`). Item a stopped without code. |
| `r4-reviews-ep3` | d-1, d-2, d-3, e-1, e-2, b-1, b-2 | Independent reviews of candidates d, e and b (`reviews/ep3/*`). |
| `r4-delivery-ep4` | package-d | The bundle, patch, `SHA256SUMS`, `REVIEW.md` and `REPORT.md` under `delivery/`. |

Candidate d was chosen over the others for these reasons:

- **b** (`ee4ce0b`, fixed 5,000,000) passed both of its reviews, but its limit leaves more quick sets undecided and it adds a shortcut to the explanation that is extra algorithm to trust.
- **c** (`d9bd830`, 1,000,000) leaves sets undecided that R3 decides in under 0.1 s. It was not reviewed.
- **e** (`90396a2`, fixed 20,000,000) passed one review; the other was partial because its timing harness failed. Its limit is not settable.
- **d** keeps R3's algorithm untouched, lets trusted callers set the limit, keeps unrelated findings on exhaustion, and has the most tests.
