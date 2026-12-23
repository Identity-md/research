# Tessera Job 2 R3 — Cross-record validation hardening

**One new Tessera commit. All 756 tests passed locally, including the 686 R2 tests.** Independent reviewers found no incorrect verdicts. Two lineage concerns remain open. A 95-record rejection took 14.4 seconds, and some impossible alternatives lack individual errors.

## Files for owner import

The [delivery directory](https://github.com/identity-md-launches/goal-3861-tessera-job-2/tree/13ad7bd6ef43265a17cb9307c514c2c5956e565c/delivery) belongs to `https://github.com/identity-md-launches/goal-3861-tessera-job-2.git` at `13ad7bd6ef43265a17cb9307c514c2c5956e565c`. The bundle preserves the separate Tessera commit below.

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| [Tessera-R3.bundle](https://raw.githubusercontent.com/identity-md-launches/goal-3861-tessera-job-2/13ad7bd6ef43265a17cb9307c514c2c5956e565c/delivery/Tessera-R3.bundle) | 6,026,581 | `dfd7eaef9dcf99462eb26546f0e65e9a3c666196fc58b510de0f9adf03123e29` |
| [Tessera-R3.patch](https://raw.githubusercontent.com/identity-md-launches/goal-3861-tessera-job-2/13ad7bd6ef43265a17cb9307c514c2c5956e565c/delivery/Tessera-R3.patch) | 60,953 | `9413137e183a817db18785cbef8297217e34cbff25bbfc3948a5ee1d7f6b85c5` |
| [SHA256SUMS](https://raw.githubusercontent.com/identity-md-launches/goal-3861-tessera-job-2/13ad7bd6ef43265a17cb9307c514c2c5956e565c/delivery/SHA256SUMS) | 167 | `947a13e4fb4d82c9b0288ccc4f92a3db3c183a55dcac0579781d5e0265b3678d` |
| [REPORT.md — independent review](https://github.com/identity-md-launches/goal-3861-tessera-job-2/blob/13ad7bd6ef43265a17cb9307c514c2c5956e565c/delivery/REPORT.md) | 10,618 | `8a4631fdf9979c1cdae0881152b22d235c8bebd919233d2bba0735dacdf69106` |

`SHA256SUMS` covers the bundle and patch. The other two digests were checked separately. The final delivery commit replaced the outdated review flagged by `b05-cases` without changing the exports.

| Tessera object | Git ID |
| --- | --- |
| R3, sole advertised ref `refs/heads/r3` | `6c15f1dc58863a3d0f23cb5351c3655adc7ab255` |
| Sole parent, [R2](https://github.com/khaed1/Tessera/commit/e78a901004b14c17735dd1d5e505d7451b4ef8af) | `e78a901004b14c17735dd1d5e505d7451b4ef8af` |
| R3 tree | `6b4ddc7bcbce580a8792b352979939871274485b` |

`git ls-remote` confirmed `khaed1/Tessera` branch `feature/job2-r2-corrections` at R2. Its parent is Job 2 `ad597a24360e538ec80025b99ed380bad31351ea`, whose parent is main `2e87b436c46d780364841a7261c42e361f0fc5f6`. The import reviewer verified complete history with no prerequisites, one commit above R2, clean `git fsck --full` and clean `git diff --check` (`b05-import`).

From the download directory, verify the files and compare the printed tip, parent and tree with the table.

```sh
sha256sum -c SHA256SUMS &&
git clone --branch r3 ./Tessera-R3.bundle Tessera-R3 &&
git -C Tessera-R3 log -1 --format='%H %P %T'
```

Alternatively, `git am /path/to/Tessera-R3.patch` on a clean branch at R2 reproduced the same parent and tree. Local committer metadata can change the patch import's commit ID.

## Changes and regression coverage

The diff has eight entries, 1,003 insertions, 33 deletions and **70 new tests**. `validateRecordSet` in `src/contracts/canonical/record-set.ts` runs the checks documented in `docs/contracts/records.md`. Schemas, identities, public API, dependencies, configuration and architecture files are unchanged.

1. **Change replacements · 18 tests** in `test/canonical-integration.test.mjs` starting at line 129. All four actions accept same-kind, same-subject replacements and reject a different kind. Correction, clarification and reassessment also reject a different canonical subject. Supersession permits a different subject of the same kind, such as replacing a duplicate identity (C §5.11). Tests cover distinct assertion IDs with identical endpoints, dangling targets and omission. Supersession still requires a replacement and purpose.

2. **Transformation occurrences · 12 tests** in the integration suite starting at line 181. Each referenced Occurrence revision must pin the exact artifact ID and revision of a declared input or output. An unresolved input supplies no match and stays unresolved, even if its description names the artifact. With all inputs unresolved, only the output can match. Tests cover mixed inputs, independent checks of multiple occurrences, historical pins, unrelated artifacts, invalid references and two declared revisions of one artifact with a third rejected.

3. **Typed lineage · 39 tests** in `test/canonical-lineage-scope.test.mjs`. `src/contracts/canonical/lineage.ts` checks models and model versions separately per source. Same-assertion `previousRevisionId` links identify history. Each affirmative head must fit some acyclic selection of one whole current head per `lineageAssertionId`. All distinct assertions and merge parents participate. Disputed or out-of-scope heads contribute no edges. Historical and disputed pins still need to resolve. Tests reject single-source cycles and impossible siblings, preserve loops formed only by pooling sources, alternatives or disputes, and cover joins, changing children, order and error paths.

   `src/contracts/canonical/derivation.ts` shares existing helpers without changing their algorithms. R2's contract text suggested one acyclic choice sufficed. The revision follows the code's stronger per-head rule. Reviewers found no architecture conflict.

4. **Completeness fixture · one round-trip test** in `test/canonical-packages.test.mjs`. `fixtures/canonical/completeness-assessment/invalid/partially-assessed-without-gap.json` moved unchanged to `fixtures/canonical/completeness-assessment/valid/partially-assessed-implicit-gap.json` (R100). The move removed the invalid inventory exception. The existing coverage test changed only its path. An omitted scoped key can supply the gap. A fully covered partial claim still needs an explicit gap.

**R2 retention.** Of 686 tests, 685 retained their names. The artifact cycle test kept its assertions and gained a title describing current artifact heads because lineage now has its own graph. The positive supersession now targets artifact `rev(5)` for artifact `rev(15)`. The old model-version `rev(4)` → artifact `rev(15)` pair now explicitly tests `wrong-kind` (`b04-release`, `b05-import`, `b05-cases`).

## Strict local checks

The import reviewer ran `TESSERA_STRICT_RUNTIME=1 npm run check` on clean R2 and R3 checkouts with Node **24.21.0** and npm **11.19.0**. Both exited **0**. Offline install (nine packages), typecheck, clean build and network-guarded tests passed with zero failures, cancellations, skips or todos. The runner counts files as suites. TAP counted 13 groups in each run.

```text
[check] OK: 686 tests passed (686 pass, 0 skipped, 0 todo) in 21 suite(s)
[check] OK: 756 tests passed (756 pass, 0 skipped, 0 todo) in 22 suite(s)
```

All four final reviewers reproduced the R3 pass. An earlier run on Node 22.23.2 and npm 10.9.8 exited 1 with 753/756 passing. Both version checks failed and streaming AC-12 measured 27.01 MiB RSS growth against a 24 MiB limit. AC-12 passed on the pinned runs. The earlier memory result remains unexplained.

## Independent findings and limits

The `r3b-final-review` code reviewer authored none of R3. These findings combine the linked review (`b05-review`) with parallel checks of the same tip.

- **Items 1, 2 and 4.** No functional defect found in 1,536 independent checks (`b05-cases`). An unresolved target prevents kind and subject comparison. Invalid declaration or occurrence pins suppress secondary mismatch errors. The primary errors still reject those sets.
- **Lineage decisions.** All 12 predictions from `lineage-cases/matrix` (`b02-matrix`) matched across 13,156 runs. `b05-cases` found zero verdict differences on 40,000 generated lineage sets and identical R2 artifact results on 8,000 sets. Separate brute-force comparisons matched in 12,000 ordered validations (`b05-lineage`) and 6,000 cases (`b05-review`). These bounded comparisons depend on the reviewers' interpretations.
- **Earlier findings retested.** The first candidate timed out after 60 seconds with 20 unrelated forks before an impossible fork. A separate case reported only one of two impossible alternatives (`b03-lineage`). R3 groups linked cycle components and reuses conflicts. Final probes handled 256 unrelated forks in tens of milliseconds and diagnosed both alternatives.
- **Open performance finding.** In `b05-lineage`, closing a chain of 12 diamonds required incompatible sibling heads. Adding a fixed two-edge cycle raised validation time from 5.36 ms to **14,408.12 ms for 95 records**. The rejection was correct. Generating its explanation in `cycleThrough` (`lineage.ts:344–389, 441`) can be expensive even for incompatible paths. This cost goes beyond the uncapped, potentially exponential search for acyclic choices described in `records.md:260–263`. Timings are local samples. No fix for this case is included.
- **Open low-severity attribution concern.** In two 2,000-case samples, `b05-review` found 41 and 25 cases where an impossible head lacked its own error. `b05-lineage` found no uncovered heads when one error could cover a shared compatible cycle in a group with no acyclic choice. Where an acyclic choice existed, `b05-cases` saw every impossible head reported. Consumers cannot assume one error per head. No incorrect verdict was demonstrated.

Files only for owner import. No push, pull request or merge on `khaed1/Tessera`. All reported checks were local. No hosted CI result is claimed.
