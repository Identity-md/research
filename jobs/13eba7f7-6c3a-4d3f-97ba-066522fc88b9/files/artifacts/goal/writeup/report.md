**Tessera Job 2 R2 is packaged as one commit directly on the requested base.** The bundle, patch, checksums and packaging report exist at the pinned goal-trunk commit below. The delivery worker and the final orchestration episode both recorded a successful `TESSERA_STRICT_RUNTIME=1 npm run check`: **686 passed, zero failed or skipped, exit 0**. All requested record families are represented. The package still has validation limits, including two integration rules proposed in the handoffs that did not land; these are disclosed below. Passing checks do not certify every contract requirement.

The goal repository is [identity-md-launches/goal-3858-tessera-job-2](https://github.com/identity-md-launches/goal-3858-tessera-job-2/tree/791711a82cd2c266a20fa667367cf952fc0a4ca6), at trunk commit `791711a82cd2c266a20fa667367cf952fc0a4ca6`. This assembly repository contains the delivery; its wave commits are not the Tessera commit's parents. The owner-facing Tessera history is inside the bundle.

| Identity | Exact value |
| --- | --- |
| Requested base, `feature/job2-canonical-records` | `ad597a24360e538ec80025b99ed380bad31351ea` |
| Base's sole parent, Job 1 `main` | `2e87b436c46d780364841a7261c42e361f0fc5f6` |
| Base tree | `b2967f8e1e856ea3a14bdae1a743919b73dd9ae9` |
| Delivered branch | `feature/job2-r2-corrections` |
| Delivered Tessera commit | `e78a901004b14c17735dd1d5e505d7451b4ef8af` |
| Delivered commit's sole parent | `ad597a24360e538ec80025b99ed380bad31351ea` |
| Delivered tree | `a6c9d1ada1e390616e781d92b354376b226c6f4a` |

The baseline worker confirmed the base SHA and sole parent before implementation. This write-up independently reconfirmed those immutable objects through the public GitHub API before checking the delivery. Historical notes report no branch drift during the goal; the report relies on pinned objects rather than a moving branch. [Baseline evidence: `b01-base`; final identity and import evidence: `b05-deliver`, goal notes episode 5.]

The four deliverable files are ordinary files under `delivery/` in that trunk commit. Each link below downloads the pinned file. All four were fetched again for this write-up, and their SHA-256 digests and sizes matched the handoff. `SHA256SUMS` covers the other three files; its own digest is recorded here separately.

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| [delivery/tessera-r2.bundle](https://raw.githubusercontent.com/identity-md-launches/goal-3858-tessera-job-2/791711a82cd2c266a20fa667367cf952fc0a4ca6/delivery/tessera-r2.bundle) | 6,006,485 | `2a945ef656893c22bb6813546f306ae3d47145b21b21e6e9bafd20e9e5edcd92` |
| [delivery/tessera-r2.patch](https://raw.githubusercontent.com/identity-md-launches/goal-3858-tessera-job-2/791711a82cd2c266a20fa667367cf952fc0a4ca6/delivery/tessera-r2.patch) | 500,338 | `da8ebc773bb4835a481953fd7d6e6f6db0a9e5bed2a28c9d22372f6203166f7b` |
| [delivery/REPORT.md](https://raw.githubusercontent.com/identity-md-launches/goal-3858-tessera-job-2/791711a82cd2c266a20fa667367cf952fc0a4ca6/delivery/REPORT.md) | 7,001 | `10a53b6c97dea8e029669d17ef40e6a75b50acdec81ef5b66224f3b6b6e90e3f` |
| [delivery/SHA256SUMS](https://raw.githubusercontent.com/identity-md-launches/goal-3858-tessera-job-2/791711a82cd2c266a20fa667367cf952fc0a4ca6/delivery/SHA256SUMS) | 243 | `1c307e82a9cc357b99866c6edd5f1506d18de73a92d8a4be8c952f8d3b8b9213` |

The payload totals **6,514,067 bytes**, below 8 MiB. The bundle advertises one branch and no prerequisite commits. Its complete history includes the existing vendored project dependencies. No new project dependency, submodule or configuration change was introduced. The redundant baseline bundle was removed from the assembly repository after packaging; its history remains in the delivery bundle. This assignment adds only this Markdown report, not another copy of the payload.

For an offline import, download the four files into one directory, verify them there, then clone the bundle into a new directory:

```sh
sha256sum -c SHA256SUMS
git clone --branch feature/job2-r2-corrections ./tessera-r2.bundle ./tessera-r2
git -C tessera-r2 rev-list --parents -n 1 HEAD
```

Alternatively, apply `tessera-r2.patch` with `git am` in a separate clean checkout at the exact base SHA. Patch application reproduces the tree; its new commit hash can differ because committer metadata differs. The bundle preserves the delivered commit hash. Running the project's strict check requires its pinned Node **24.21.0** and npm **11.19.0**. Nothing was pushed, opened as a PR or merged on `khaed1/Tessera`; no hosted CI success is claimed.

The implementation maps to the brief as follows. **C** means the pinned `docs/architecture/canonical-data-contracts-and-domain-interface-specifications.md`; §§12.3–12.7 and §19 are its Contract 2 requirements. Module names in this table are under `src/contracts/canonical/`, and schema names are under `schemas/`. Research designs informed the work; the delivered code determines the behavior stated here.

| Brief item | Contract sections | Delivered implementation and boundary |
| --- | --- | --- |
| 1 — Release Assertion | C §§5.3–5.5 | `release-lineage.ts`, `release-assertion-record.v1.schema.json`: independently identified and attributed publication claims about a version, artifacts, or both; separate assertion and event times. |
| 1 — Manifest and Completeness Assessment | C §§5.7–5.8, 5.11–5.14 | `packages.ts`, `package-manifest-record.v1.schema.json`, `completeness-assessment-record.v1.schema.json`: declarations and observations remain distinct; assessments pin an exact manifest revision, record criteria, assessor, method, evidence and limitations, and support seven outcomes. Explicit component subsets and coverage checks are integrated. |
| 1 — Occurrence/Acquisition and Transformation | C §§5.3–5.4, 5.9, 5.13–5.14 | `artifact-events.ts`, `occurrence-record.v1.schema.json`, `transformation-record.v1.schema.json`: receipts have their own identities and exact artifact pins; acquisition keys remain external and source-scoped. Transformations record exact or explicitly unresolved inputs, an output, operation context and effect. No identity or integrity result is inferred. |
| 2 — Typed lineage | C §§5.5, 12.4 | `release-lineage.ts`, `lineage-assertion-record.v1.schema.json`: attributed `fork`, `continuation`, `fine-tune`, `adapter-of`, `merge-of`, `reimplementation`. Endpoints are all Models or all ModelVersions; merge requires at least two distinct parents. Competing claims remain separate. |
| 3 — Source | C §§12.3, 5.14 | `records.ts`, `source-record.v1.schema.json`: optional asserted and verified identities, attributed control evidence, capture context, affiliations, validity and observation periods, confidence, limitations and disclosure restrictions. Absence implies no trust or verification. |
| 4 — Corrections | C §§5.11, 12.7, 19 | `changes.ts`, `change-record.v1.schema.json`: attributed correction, clarification, reassessment, withdrawal, supersession and dispute records, with time, exact target revision and scope. Corrections require a reason; disputes may omit grounds. Supersession requires replacement and purpose. Original records remain addressable. See replacement compatibility limitation below. |
| 5 — Unknown fingerprint | C §§5.6, 5.11 | `records.ts`, `integrity.ts`, `artifact-record.v1.schema.json`: explicit `fingerprints: "unknown"`, distinct from a nonempty fingerprint array. Projection to Job 1 fails explicitly when fingerprint or length is unknown. |
| 6 — Derivation cycles | C §§5.9, 5.11–5.12 | `derivation.ts`, called by `record-set.ts`: checks current artifact snapshots separately by source, with the precise fork rule below. Historical and disputed claims remain in the set and retain reference checks. |
| 7a — Shared status | C §5.11; logical model §5–§6.1; architecture baseline §13.5; C §§51–52 | `status.ts`, `status.v1.schema.json`: independent intake disposition, archive class and custody dimensions, without lifecycle transitions. |
| 7b — Finding and integrity mapping | C §§12.5–12.6, 19; C:858 and C:1749 | `finding.ts`, `finding.v1.schema.json`: target claim/question, scope, evidence, assessor/process, method, result, limitations, time and history links. Explicit exact/lossy/unmapped vocabulary conversion. |
| Cross-family integration | C §§5.3, 5.11–5.14, 12.3–12.7 | `index.ts`, `records.ts`, `record-set.ts`, existing `docs/contracts/records.md`: public exports, dispatch and set validation for eleven record kinds. Finding and Status remain standalone values. |

The eleven canonical kinds are `model`, `model-version`, `artifact`, `source`, `release-assertion`, `lineage-assertion`, `package-manifest`, `completeness-assessment`, `occurrence`, `transformation`, and `change`. IDs retain lowercase UUIDv4 URNs; Job 1's `artifactId` remains an opaque string. The `package-manifest` discriminator preserves the existing tests rejecting literal `manifest`; the implemented manifest ID prefix is `urn:tessera:manifest:`. New records do not infer model ownership, artifact membership, custody, truth or publication identity from matching labels or bytes. [Implementation evidence: `b03-source`, `b03-release-lineage`, `b03-packages`, `b03-events`, `b03-changes`; refinements `b04-events`, `b04-changes`, `b04-coverage`; integration `b05-deliver`.]

Set validation resolves nested Source references, release/lineage endpoints, resolved manifest components, exact artifact/manifest/occurrence revision ownership, and change target/replacement/evidence revisions. It checks change pointers against the retained target and assessment entry coverage against the pinned manifest. Duplicate identities, wrong kinds, wrong subjects, dangling references and structural predecessor cycles remain errors. These checks cover historical and disputed revisions too. Evidence URNs and acquisition keys are external references rather than resolvable canonical set members.

The final derivation rule is **per source, every current head must participate in at least one acyclic selection of one whole head per artifact**. Different heads may have different acyclic witnesses. A current head has no same-artifact successor in the supplied set. Its affirmative edges are `asserted`, `observed`, `verified` and `inferred`; `disputed` edges are preserved but do not enter that source's structural graph. A head containing no affirmative edge for that source provides an empty option. Only Artifact `derivedFrom` edges participate.

| Situation | Final cycle behavior |
| --- | --- |
| One source affirms a loop among current, unambiguous snapshots | Reject with `derivation-cycle`. |
| A loop requires pooling different sources, disputed edges, or historical snapshots | Preserve those claims; do not reject for that pooled loop. |
| Forked heads are incompatible together but each has an acyclic interpretation | Preserve all heads; select no winner. |
| Every combination loops, or one head is impossible despite an acyclic sibling | Reject the structurally impossible case. |
| A historical/disputed claim names a missing Source or artifact | Still reject the unresolved reference. |

This is a snapshot-consistency policy, not an algorithm prescribed by C. Dropping an edge in a successor does not establish that its source withdrew the earlier claim. No source authority or retirement judgment is implemented. `b03-cycle-review` exposed the initial multi-fork defect; `b04-derivation` repaired it, retained the 12,000-artifact regressions, and reported agreement with exhaustive selection on 2,000 small cases. That comparison was a refinement-worker check, not a fresh fuzz run in this write-up. Heavily forked cyclic inputs can take quadratic work. [Final source: `src/contracts/canonical/derivation.ts`; goal notes episodes 3–5.]

For unknown fingerprints, an empty array, null or a mixture of unknown and known values is not an alternative encoding. `projectArtifactReference` throws `RecordValidationError` at `/fingerprints` for explicit unknown; unknown byte length independently blocks projection at `/byteLength`. `validateVerificationResultFor` validates the Job 1 result first and then demands a matching expected reference. Null expected digest/length cannot bind an exact assertion; null observed values can coexist with a complete matching expected reference and an `unverifiable` outcome. The earlier recommendation to relax expected-value matching was declined and covered by regressions. No digest or length is manufactured. [Evidence: `b01-fingerprint`, `b03-prior-check`, `b04-binding`, goal notes episode 5.]

The shared status object requires `schemaVersion: "1"` and at least one independently supplied dimension:

| Dimension | Wire values |
| --- | --- |
| Intake disposition | `accepted-for-review`, `needs-information`, `rejected-at-intake`, `withdrawn-closed` |
| Archive class | `core`, `historical-registry` |
| Custody state | `declared`, `observed`, `integrity-checked`, `recently-retrievable` |

These are separate from assertion status. A custody label supplies no integrity outcome or freshness proof. Finding likewise separates a claim/question from its conclusion and carries its own history links; it does not automatically promote a Job 1 result. The integrity conversions preserve their fidelity labels:

| Direction | Source → destination | Fidelity |
| --- | --- | --- |
| Both directions | `match`, `mismatch`, `partial`, `unknown` → same value | `exact` |
| C:858 → C:1749 | `unverifiable` → `inconclusive` | `lossy` |
| C:1749 → C:858 | `inconclusive` → `unknown` | `lossy` |
| C:1749 → C:858 | `invalid-reference` → `unverifiable` | `lossy` |
| C:1749 → C:858 | `not-assessed` → `null` | `unmapped` |

The unmapped null is an explicit conversion result, not a missing deliverable. Consumers must retain the original value when a conversion loses meaning. These conversions concern the two C vocabularies, not Job 1 CLI outcomes. [Evidence: `b01-status`, `b01-finding`, `b03-prior-check`, goal notes episode 5; final `status.ts` and `finding.ts`.]

The patch changes **146 files: 8 modified and 138 added, with 10,362 insertions and 96 deletions**. Its exact inventory is in the delivered patch. The eight modified paths are:

- `docs/contracts/records.md`
- `fixtures/canonical/source/valid/full.json`
- `schemas/artifact-record.v1.schema.json`
- `schemas/source-record.v1.schema.json`
- `src/contracts/canonical/index.ts`
- `src/contracts/canonical/integrity.ts`
- `src/contracts/canonical/record-set.ts`
- `src/contracts/canonical/records.ts`

The additions are grouped below; brace notation expands the listed filenames rather than denoting unspecified files.

| Added group | Count | Paths |
| --- | ---: | --- |
| Modules | 7 | `src/contracts/canonical/{artifact-events,changes,derivation,finding,packages,release-lineage,status}.ts` |
| Record schemas | 7 | `schemas/{change,completeness-assessment,lineage-assertion,occurrence,package-manifest,release-assertion,transformation}-record.v1.schema.json` |
| Standalone schemas | 2 | `schemas/{finding,status}.v1.schema.json` |
| Test files | 10 | `test/canonical-{artifact-events,changes,derivation-scope,finding,fingerprint,integration,packages,release-lineage,source-r2,status}.test.mjs` |
| Fixtures | 112 | Under `fixtures/canonical/`: change 4; completeness-assessment 32; lineage-assertion 8; occurrence 15; package-manifest 30; release-assertion 6; source 1; transformation 16. |

The packaging report's “113 fixture files” counts **112 additions plus the modified Source fixture**, not 113 additions. All 117 paths present in Job 1 retain their modes and blobs. No existing test file, dependency manifest, toolchain configuration or architecture document changes. The final Tessera tree has 353 files and contains no `r2/`, `inputs/`, `delivery/` or `verification/` assembly paths. [Evidence: episode 5 inventory; independently confirmed from the patch and base trees in this write-up.]

The exact final strict-check result, recorded on the delivered commit by `b05-deliver` and repeated on an imported clone in goal notes episode 5, is:

```text
Command: TESSERA_STRICT_RUNTIME=1 npm run check
Node: v24.21.0
npm: 11.19.0
Exit: 0
ℹ tests 686
ℹ suites 13
ℹ pass 686
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
[check] OK: 686 tests passed (686 pass, 0 skipped, 0 todo) in 21 suite(s)
```

The runner's 21 suites are test files; Node's 13 suites are its grouping count. Offline installation from the existing vendor files, typecheck, clean build and guarded tests passed, with the imported tree clean afterwards. These are recorded execution results; this report-only step did not rerun npm or hosted CI.

| Verification scope | Recorded result and provenance |
| --- | --- |
| Untouched pinned base | Exit 0; 422 pass, no skips/todos; 11 test files. `b01-base`. |
| Combined refinement tree before final integration | Exit 0; 658 pass, no skips/todos; 20 test files. Goal notes episode 4. |
| Final package and independent imported clone | Exit 0; 686 pass, no skips/todos; 21 test files. `b05-deliver`, goal notes episode 5. |
| Seven original Job 1 files, standalone `node --test` | 270 tests: 267 pass, 0 fail, 3 skipped. Those three need the check runner's network guard and run in the full check, which has zero skips. Goal notes episode 5. |
| Four original Job 2 files, standalone | 153/153 pass. Goal notes episode 5. |

All original test files are retained unchanged. The original 422 cases were 270 Job 1 plus 152 Job 2. Source `valid/full.json` now covers the new optional schema properties because an existing test requires that coverage; its old content is preserved exactly in added `valid/legacy-full.json`. The fixture loop consequently adds one case: **423 cases in the original files**, plus **263 in the ten new files**, equals the observed 686. This arithmetic explains the observed run; it does not substitute for one.

One new R2 fixture, `fixtures/canonical/completeness-assessment/invalid/partially-assessed-without-gap.json`, remains under `invalid/` although it is valid alone. An omitted assessment entry can represent an unassessed component; only the pinned manifest determines whether a gap actually exists. Its tests therefore cover both accepted and rejected set contexts. The directory name is misleading and remains a documented limitation. No original Job 2 test was relaxed for this change. [Evidence: `b03-source`, `b04-coverage`.]

The delivery worker's first integration check failed 1 of 658 cases because the guide omitted public exports; the guide was corrected. A later run failed 3 of 686 new integration expectations concerning coverage, replacement and cycle paths; those expectations were changed to the implemented behavior. These repairs preceded the final passing run. In particular, changing a replacement expectation did not add the stricter replacement compatibility rules proposed in the handoffs. Earlier event/binding workers also reported runtime-pin failures; they are not counted as successful strict checks. The combined pinned-runtime runs above provide the final execution evidence.

Package verification has two evidence levels. Episode 5 records successful checksums, `git bundle verify` in an empty repository with complete history, an isolated clone and `git fsck`, sole-parent verification, and `git am` on the base producing the delivered tree. This write-up independently verified all 23 handed-input digests, fetched and hashed all four delivery files, checked the checksum entries, and confirmed one bundle ref without prerequisites and one patch commit. It also applied all 146 textual diffs **in memory** to the public pinned base, checked every changed blob ID, and reconstructed Git tree `a6c9d1ada1e390616e781d92b354376b226c6f4a`. All 117 Job 1 file modes/blobs match; the legacy Source fixture equals the original. The inspected `record-set.ts` and `derivation.ts` staging files match those reconstructed from the patch. This step did not rerun bundle clone/fsck or behavior tests and does not present its byte checks as behavioral certification.

The remaining limits and gaps are material to interpreting the delivery:

- **Two proposed integration checks did not land.** Change target, replacement and evidence revisions resolve, but a replacement need not share the target's kind or subject. This is broader than `b03-changes`/`b04-changes` requested. Also, transformation occurrence pins resolve to an occurrence of the stated identity, but the validator does not compare that occurrence's artifact pin with a transformation input/output or enforce an extent-based completeness rule. The latter was proposed in `b03-events`; inspection of the final transformation branch found no such comparison. This is a source-inspection finding, not a newly executed counterexample. Both would need a later R2 validation-hardening change if those stronger semantics are required. [Delivered set-validator branches](https://github.com/identity-md-launches/goal-3858-tessera-job-2/blob/791711a82cd2c266a20fa667367cf952fc0a4ca6/r2/src/contracts/canonical/record-set.ts#L223).
- **Graph scope is limited.** Typed model/version lineage is checked for direct self-parenting, not cross-assertion cycles. Transformations and acquisitions add no artifact graph edges. Snapshot validity neither retires historical testimony nor emits a separate conflict-assessment record.
- **Finding and Status are standalone.** They are publicly exported and individually validated, but are not `validateRecordSet` members. Finding history/evidence/claim links therefore have no set-wide resolution or cycle validation. There is no Job 1-to-Finding assessment workflow.
- **Evidence and authority remain unproven.** Source identity labels, different verifier IDs and evidence URNs do not prove independence, authority or truth. External evidence and acquisition keys are not dereferenced. Disclosure fields do not enforce access or redact free text. Full evidence resolution belongs to a later Contract 2 Evidence & Provenance stage; disclosure enforcement belongs to a later access-control stage.
- **Time and schema compatibility are limited.** Release/lineage known times require RFC 3339; other families allow broader text, including approximate values such as `2026-03`. Source periods use day intervals. Artifact and Source v1 schemas changed in place because Job 2 is an unreleased candidate; older closed-schema readers reject the additions.
- **Independent review is incomplete.** Earlier `prior-check` and `cycle-review` items ran, and episode 5 independently imported and checked the package. The planned separate post-integration audit/verify targets did not run. No `verification/audit.md` or `verification/import-check.md` exists; neither is promised as delivered evidence. Final integration tests were authored by the integrating worker.

These qualifications follow the code when background documents or earlier proposals differ. In particular, C §5.6's fingerprint requirement is reconciled with §5.11's explicit-unknown allowance; the old guide's all-revision cycle union was replaced with the documented snapshot policy; the two integrity vocabularies remain visibly non-equivalent. A proposal for a same-subject correction replacement must not be mistaken for an implemented rule.

No record family in item 1 was deferred: Acquisition is represented by Occurrence plus its source-scoped external acquisition key. Database, persistence, authentication, API, network behavior, Hub, blockchain and workflows remain outside the brief. No new architecture documents were added. There is no missing input or failed download preventing access to the four-file payload. The absent audit artifacts and validation gaps above are real omissions; no audit outcome, CI success, test result or missing evidence was fabricated. Fixture identities and fingerprints are test data, not observations of actual releases or acquisitions.

For provenance, the handed `goal.json` records five settled batches, **23 accepted items**, and four merged code waves. Each item supplied a bounded contribution or review report; the final item integrated and packaged the accumulated work.

| Batch | Items and result evidence | Landed result |
| --- | --- | --- |
| `r2-start` | 5: baseline, fingerprint, cycles, status, Finding; `b01-base`, `b01-fingerprint`, `b01-cycles`, `b01-status`, `b01-finding` | Wave `44b135c61b8b52a5d883f4e35294dfa5527f6be8`; baseline bundle plus scoped source/schema/test contributions and reports. |
| `contract-review` | 5 focused designs: release/lineage, manifest, occurrence, Source, corrections; corresponding five `b02-*` inputs | Research reports, not implementation or a combined test result. The corrections result was source-flagged without a supplied reason; subsequent decisions treated its proposals as nonbinding and checked primary code/text. |
| `r2-contracts` | 7: Source, release/lineage, packages, events, changes, prior-check, cycle-review; corresponding seven `b03-*` inputs | Wave `b95fc483d074bfea6c9b83231fcf3e58c52ea1d9`; scoped contracts plus two reviews. |
| `r2-refine` | 5: derivation, events, changes, coverage, binding; corresponding five `b04-*` inputs | Wave `3640888b81040e6fdeaceaa24b1a786c1a58ec89`; focused repairs and regressions with reports. |
| `r2-ship` | 1: integration and delivery; `b05-deliver` | Wave `791711a82cd2c266a20fa667367cf952fc0a4ca6`; four persistent delivery files and final result report. |

The full expanded historical batch briefs and item variables are not present in the handed snapshot: it contains brief previews and aggregate counts. Their complete “one item / required result contents” wording cannot be independently rechecked here. No new batch is spawned by this report. Source IDs above identify the supplied reports, which are summarized here rather than promised as additional Git files. The final worker report's supplied SHA-256 is `0d801720d38628a26ec56228980a1dbd9b7912ae77667674b7b2b80bcfc286f3`.

The prior closeout decision is represented below as one JSON object in the reference shape. This report-only assignment names no separate decisions-file output, so no additional file is created.

```json
{
  "notes": "Close out the existing Tessera R2 package at goal trunk 791711a82cd2c266a20fa667367cf952fc0a4ca6. Report the verified delivery files and recorded 686-test strict result, with the validation gaps and absent separate audit explicitly disclosed. No further batch is requested.",
  "finish": true
}
```
