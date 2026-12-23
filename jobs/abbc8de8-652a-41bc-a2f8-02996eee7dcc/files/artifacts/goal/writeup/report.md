# Tessera Job 2 — Canonical Records & Shared Contracts: delivery report

## 1. Outcome

Job 2 is implemented as one additive commit on top of Tessera `main` as it stood after Job 1. It adds four canonical records (Model, Model Version, Artifact, Source), their TypeScript types, five JSON Schemas, validators and parsers, a record-set validator for relationships, 81 JSON fixtures, four test suites and one field guide.

- All 98 files in the change are additions. No Job 1 file, configuration file or vendored dependency is modified.
- The full project check passes on the feature commit: **422 tests, 0 failed, 0 skipped** (270 Job 1 tests retained, 152 added), with offline install, typecheck and clean build.
- **Nothing was pushed to `khaed1/Tessera` and nothing was merged into its `main`.** The feature branch is delivered as a Git bundle and a patch; publishing it and merging it are yours to do and approve.

Some architecture items are deliberately not in this first version; they are listed in section 8 together with one behaviour I found while checking that you should decide on.

### Where everything is

| What | Value |
| --- | --- |
| Upstream repository | https://github.com/khaed1/Tessera |
| Base: upstream `main` (still this commit on 2026-12-23) | `2e87b436c46d780364841a7261c42e361f0fc5f6`, tree `e60a45607d52f56b6b6e0bbf8a5c8a4202023dec` |
| Feature branch | `feature/job2-canonical-records` |
| Feature commit (one commit, parent = base) | `ad597a24360e538ec80025b99ed380bad31351ea`, tree `b2967f8e1e856ea3a14bdae1a743919b73dd9ae9` |
| Goal repository (trunk) holding the code and the delivery files | https://github.com/identity-md-launches/goal-3853-tessera-job-2.git |
| Trunk commit the waves reached | `e76b85de8b30f85c2e9726ffdc248e4c0dcfd29b` (branch `main`) |
| Delivery folder in the trunk | `delivery/tessera-job2/` |

The trunk is a working repository managed by the network, not a fork of yours. Its history is: empty start `0243d7d` → import of your `main` tree `640c777` (same tree as your base, different commit id) → first Job 2 candidate `9c7d760` → final `e76b85d`. Its commits are not ancestry you would merge. The commit to review is the feature commit, which sits directly on your `main` and exists inside the bundle and the patch.

At trunk `e76b85d`, every file outside `delivery/tessera-job2/` is identical to the feature commit's tree (checked, zero differences).

### Delivery files (`delivery/tessera-job2/` at trunk `e76b85d`)

| File | Bytes | SHA-256 |
| --- | --- | --- |
| `job2.bundle` | 44,660 | `a95345baabe71ccc784c1ee9d46e3a6fcf0e5237818598f4a1b9fd1c2ba346b3` |
| `0001-feat-add-canonical-records-and-shared-contracts.patch` | 176,683 | `c1b51e0dd37c1a3f335faef8e35c6bc1ebeb02d0eb182abaf48dc74c0ffa4858` |
| `REPORT.md` (the implementing worker's own report) | 4,917 | `930e2d1a45b2f65123eeef7114223809095307cb02e4527543026e194c184055` |
| `SHA256SUMS` (covers the three files above) | 279 | `3091580f5c5b3b3394fb1d3829b5b99b245735fefdde18736549065333c37348` |

The bundle is incremental: it carries only the feature commit and needs the base commit to be present in the repository that fetches it.

## 2. How to take delivery and review

```sh
# 1. get the delivery files
git clone https://github.com/identity-md-launches/goal-3853-tessera-job-2.git job2-delivery
git -C job2-delivery checkout e76b85de8b30f85c2e9726ffdc248e4c0dcfd29b
(cd job2-delivery/delivery/tessera-job2 && sha256sum -c SHA256SUMS)

# 2. bring the branch into your own clone of Tessera
git clone https://github.com/khaed1/Tessera.git && cd Tessera
git bundle verify ../job2-delivery/delivery/tessera-job2/job2.bundle
git fetch ../job2-delivery/delivery/tessera-job2/job2.bundle \
  feature/job2-canonical-records:feature/job2-canonical-records
git rev-parse feature/job2-canonical-records            # ad597a24360e538ec80025b99ed380bad31351ea
git rev-parse 'feature/job2-canonical-records^{tree}'   # b2967f8e1e856ea3a14bdae1a743919b73dd9ae9

# 3. review and check (Node 24.21.0 with its bundled npm 11.19.0)
git switch feature/job2-canonical-records
git diff --stat HEAD^ HEAD                              # 98 files changed, 3183 insertions(+)
TESSERA_STRICT_RUNTIME=1 npm run check                  # expect: 422 tests passed ... in 11 suite(s)
```

Alternative to the bundle: on the base commit, `git am --whitespace=error ../job2-delivery/delivery/tessera-job2/0001-feat-add-canonical-records-and-shared-contracts.patch`. The commit id will differ (your committer identity and date) but `git rev-parse 'HEAD^{tree}'` must print `b2967f8e…`.

The feature commit's author is the neutral placeholder `Tessera Job 2 <job2@tessera.invalid>`; re-author it if you want a real identity on it. Pushing the branch (`git push origin feature/job2-canonical-records`) and opening a pull request are your steps. Start reading at `docs/contracts/records.md`.

## 3. What was built

Entry point: `src/contracts/canonical/index.ts` (after build, `dist/contracts/canonical/index.js`). It is a submodule next to Job 1's `src/contracts/index.ts`, which is untouched.

### 3.1 Records

Every record is a closed JSON object with `schemaVersion: "1"` and a `recordType`. Shared fields: `revisionId` (required), `previousRevisionId` (optional, the earlier revision of the same subject), `description` (optional), and on every record except Source an optional `sources` list of `{ relation, sourceId }` with `relation` one of `asserted-by`, `published-at`, `captured-from`, `copied-from`, `observed-by`.

| Record | Schema file | Required fields beyond the shared ones | Optional fields |
| --- | --- | --- | --- |
| `ModelRecord` (`model`) | `schemas/model-record.v1.schema.json` | `modelId`, `name` | `alternativeNames` |
| `ModelVersionRecord` (`model-version`) | `schemas/model-version-record.v1.schema.json` | `modelVersionId`, `modelId` (a Model ID or the exact string `unresolved`) | `versionLabel` |
| `ArtifactRecord` (`artifact`) | `schemas/artifact-record.v1.schema.json` | `artifactId`, `scope`, `fingerprints` (one or more), `byteLength` (integer or `null`), `memberships`, `derivation`, `derivedFrom`, `disclosureClassification` | `acquisitions`, `limitations`, `conflicts`, `name`, `mediaType`, `format`, `role` |
| `SourceRecord` (`source`) | `schemas/source-record.v1.schema.json` | `sourceId`, `sourceType` | `name`, `location` |

`schemas/record-common.v1.schema.json` holds the shared definitions (identifier patterns, source references, text rules). All schemas are JSON Schema draft 2020-12 with `$id` under `https://github.com/khaed1/Tessera/schemas/`, like Job 1's.

Field rules worth knowing:

- Optional fields are omitted when absent. `null` is accepted only for `byteLength`, where it means "size unknown"; `0` means a known empty file.
- Optional lists are omitted rather than empty. Text must contain a non-whitespace character and is otherwise kept exactly as given.
- `derivation` is `original`, `derived`, `reconstructed` or `unknown`. `derived` needs at least one parent in `derivedFrom`; `reconstructed` may have none; `original` and `unknown` need an empty list.
- `disclosureClassification` is `public`, `restricted`, `confidential`, `personal-sensitive`, `mixed` or `unknown`. It is a descriptive label and grants or enforces nothing.
- `sourceType` is one of the eleven kinds the architecture lists for a Source Record (§12.3), plus `unknown`.

### 3.2 Identity and versioning rules

- **Model, model version, source and revision identifiers** are exactly `urn:tessera:<kind>:<lowercase UUIDv4>` with kind `model`, `model-version`, `source` or `revision`. Upper case, surrounding whitespace, a final newline, another UUID version and the wrong kind prefix are all rejected. Nothing is trimmed, case-folded or otherwise normalized: the canonical form is the only accepted form.
- **`artifactId`** keeps Job 1's form unchanged: any nonblank string, compared exactly, never derived from a fingerprint.
- **Three separate things**: the subject identifier (which model, version, artifact or source), the revision identifier (which exact record content), and `schemaVersion` (which wire format). A version label or release name is a fourth, purely descriptive thing.
- A changed record is a new revision with a new `revisionId` that names its predecessor; the subject identifier stays the same across renames, relocations and metadata changes.
- Equal names, labels or fingerprints never merge two identities.
- **Model identity, artifact identity and file integrity are kept apart**: an Artifact Record holds identity and fingerprint *assertions*; a verification *finding* stays a Job 1 Verification Result and is never stored in the record.

### 3.3 Relationships

- **Version → model**: `ModelVersionRecord.modelId` names one model, or is `unresolved`. A later revision may resolve a pending version; two resolved revisions of one version must name the same model.
- **Artifact → versions** (`memberships`): each entry is `{ modelVersionId, sourceId, status }`. Many-to-many: several artifacts may belong to one version, and one artifact to several versions.
- **Artifact → parent artifacts** (`derivedFrom`): each entry is `{ artifactId, sourceId, status }`.
- **Attribution**: every membership and derivation edge names the source that makes the claim and a `status` of `asserted`, `observed`, `verified`, `disputed` or `inferred`. Two sources may disagree about the same target; one source may state only one status per target in a list per revision.
- **Source and provenance references**: record-level `sources`, plus optional `acquisitions` on an artifact (`{ sourceId, acquisitionId }`, the acquisition id being opaque text scoped to that source and never dereferenced).

`validateRecordSet(records)` checks a self-contained array in any order. It validates each record first, then reports:

| Finding | Cause |
| --- | --- |
| `duplicate-id` | a repeated `revisionId`; one identifier used for two kinds; two first revisions of one subject; an `artifactId` equal to a revision id |
| `dangling-reference` | a referenced model, version, artifact, source or predecessor is not in the set |
| `wrong-kind` | the identifier belongs to another kind of record |
| `wrong-subject` | the predecessor is a revision of another subject |
| `predecessor-cycle` | predecessors lead back to the same revision |
| `ambiguous-model` | resolved revisions of one version name different models |
| `derivation-cycle` | a derivation edge leads back to an ancestor |

Uniqueness is checked within the supplied set only; there is no registry and no global uniqueness claim. Forked revisions (two revisions following the same predecessor) are kept, and no revision is chosen as "current".

### 3.4 Reuse of Job 1

- `projectArtifactReference(record, algorithm)` returns a Job 1 **Artifact Reference** (the existing five fields) for one asserted algorithm, validated by Job 1's own parser. It throws when the record does not assert that exact algorithm or its `byteLength` is unknown. No second copy of a reference is stored in the record.
- `validateVerificationResultFor(record, result)` runs Job 1's **Verification Result** validator first, then requires the result to name this record's `artifactId`, `scope`, an asserted algorithm with its digest, and its known length; otherwise it reports `record-mismatch`. Acceptance means "this finding is about this record", not "the bytes match": a `mismatch` result is a legitimate, accepted finding.
- Validators return Job 1's `ValidationResult` / `ValidationIssue` shapes. `ArtifactRecord.fingerprints` uses Job 1's `ContentFingerprint` type, and the artifact schema references Job 1's `artifact-reference.v1` definitions by `$id`.
- Job 1's `ContractName` union and `ContractValidationError` are not widened; canonical parsers throw their own `RecordValidationError`.

### 3.5 Validation and serialization

- `validate*` functions return a result; each has a `parse*` twin that returns the value or throws `RecordValidationError`. `validateCanonicalRecord` dispatches on `recordType`.
- Accepted values are returned as the same object, never copied, defaulted, coerced or stripped (Ajv runs with `coerceTypes`, `useDefaults` and `removeAdditional` off).
- `decodeRecordJson(text)` is the JSON entry point. On top of Job 1's `decodeContractJson` it rejects a repeated property name at any depth, including an escaped spelling such as `"a"` and `"\u0061"`, which plain `JSON.parse` silently collapses.
- Encoding is plain `JSON.stringify`. Property order has no meaning and v1 defines **no canonical byte form**: serialized records must not be hashed or compared as bytes.
- The contracts import only `node:fs` (to read the schema files beside the build) and Ajv. There is no database, API framework, storage provider, network or blockchain dependency.

### 3.6 Compatibility and schema-evolution policy (as documented in `docs/contracts/records.md`)

- `schemaVersion` (exported as `RECORD_SCHEMA_VERSION`, `"1"`) is the format of a record, independent of its revision and of the model version it describes.
- A published schema is fixed. Adding, removing or redefining a field, an enum value or a rule needs a new `schemaVersion` and new schema files, even for an added optional field. Documentation fixes do not.
- Readers reject versions, record types and fields they do not know; they never drop them or fall back.
- A later version keeps v1 validation available and never reinterprets v1 records. Conversion is explicit and produces a new revision.
- Job 1's contracts are unchanged, and an Artifact Reference or Verification Result is not a canonical record.
- Job 2 v1 is labelled an **unreleased review candidate**: until you accept it, it may still change in place (it already did once, see section 9). After acceptance the rules above apply.

## 4. Key design decisions

1. **Additive submodule, Job 1 untouched.** New code lives in `src/contracts/canonical/`; `src/contracts/index.ts`, `package.json`, `tsconfig.json`, the lockfile and `vendor/` are unchanged, and no dependency was added. `package.json` has no `exports` map, so consumers import the submodule path directly.
2. **Typed UUIDv4 URNs for new identifiers; opaque `artifactId` kept.** The architecture leaves identifier syntax open (canonical data contracts §5.4, "Open design decision"). The URN form is this job's choice, not a pre-existing rule; `artifactId` stays compatible with every Job 1 reference.
3. **Reject, never normalize.** Non-canonical identifiers, unknown fields, unknown versions, `null` in place of an omitted field and duplicate JSON names are errors.
4. **Subject, revision and schema version are three separate axes**, so a record can be corrected without changing what it identifies.
5. **Explicit `unresolved` model** rather than an optional or nullable `modelId` (§5.5 item 2: a version resolves to one model or is explicitly unresolved).
6. **Attributed, typed edges** for membership and derivation, each with its own source and status, so that conflicting claims stay separately attributable (§5.4 item 6, §12.4).
7. **One scope and one length per Artifact Record, at most one fingerprint per algorithm**, so each fingerprint projects to exactly one Job 1 Artifact Reference.
8. **At least one fingerprint** per artifact (§5.6 requires one or more). An artifact with no known fingerprint cannot be recorded in v1.
9. **Record sets are self-contained.** A single record may be validated alone with unresolved external links; relationship checks happen only in `validateRecordSet`.
10. **Integrity proves nothing else.** A fingerprint, a `verified` status or an accepted Verification Result implies no authenticity, rights or provenance.

## 5. Changed files (98, all added, relative to base `2e87b436`)

| Area | Files |
| --- | --- |
| `src/contracts/canonical/` (5) | `index.ts` (14 lines), `records.ts` (285), `record-set.ts` (184), `integrity.ts` (54), `json.ts` (36) |
| `schemas/` (5) | `model-record.v1.schema.json`, `model-version-record.v1.schema.json`, `artifact-record.v1.schema.json`, `source-record.v1.schema.json`, `record-common.v1.schema.json` |
| `test/` (5) | `canonical-records.test.mjs`, `canonical-relationships.test.mjs`, `canonical-compat.test.mjs`, `canonical-conformance.test.mjs`, `support/canonical/index.mjs` |
| `docs/contracts/` (1) | `records.md` (245 lines) |
| `fixtures/canonical/` (82) | `README.md` and 81 JSON fixtures |

Fixtures by folder (valid / invalid): `model` 2 / 12, `model-version` 3 / 11, `artifact` 4 / 15, `source` 2 / 10, `sets` 4 / 14, `json` 0 / 4 (texts the decoder must reject). The exact list is `git diff --name-only HEAD^ HEAD` on the feature branch; it is also the `featureFiles` list in the result `tessera-job2-conformance-release/release`.

The trunk additionally holds the four delivery files of section 1, which are outside the feature commit.

## 6. Checks and results

The project's own check is `TESSERA_STRICT_RUNTIME=1 npm run check` (`scripts/check.mjs`): offline `npm ci` from `vendor/npm` with scripts disabled, `tsc --noEmit`, a clean build, then `node --test` behind a network guard. Runtime: Node 24.21.0 with npm 11.19.0, as `package.json` pins.

### 6.1 Reported by the implementing worker (result `tessera-job2-conformance-release/release`)

| Scope | Exit | Result |
| --- | --- | --- |
| Pinned Job 1 base | 0 | 270 passed, 0 failed, 0 skipped |
| Feature commit | 0 | 422 passed, 0 failed, 0 skipped, 0 todo, 11 test files; install, typecheck, build each exit 0 |
| Final trunk worktree | 0 | 422 passed, 0 failed, 0 skipped, 0 todo, 11 test files |
| Test names | 0 | all 270 retained, 152 additional |
| Bundle verify and fetch into a fresh base; patch `git am --whitespace=error` on a fresh base | 0 | exact feature commit / exact feature tree |
| `git diff --check` on the feature commit | 0 | clean |

The worker also reported, honestly, the failing runs on the way: an `npm ci` refusal (`EALLOWSCRIPTS`) in its environment that it worked around with a scratch launcher without changing project configuration, a stale field table in the guide caught by a test, and one wrong expected path in a new test. All were fixed before the final runs.

### 6.2 Re-run for this write-up

I repeated the checks from public sources only: a fresh clone of `khaed1/Tessera`, a fresh clone of the trunk at `e76b85d`, and the official `node-v24.21.0-linux-x64` archive (SHA-256 verified against the published `SHASUMS256.txt`; it reports npm 11.19.0). The check ran in a clean environment with only `PATH`, `HOME`, `TMPDIR` and `TESSERA_STRICT_RUNTIME` set.

| Check | Result |
| --- | --- |
| `git ls-remote` upstream | `main` = `2e87b436…`; no `feature/job2-canonical-records` ref exists upstream |
| `sha256sum -c SHA256SUMS` | 3 of 3 OK |
| Bundle | verifies; carries `feature/job2-canonical-records` = `ad597a24…`, requires `2e87b436…`; after fetch: tree `b2967f8e…`, parent `2e87b436…` |
| Patch on a fresh base, `git apply --check --whitespace=error` then `git am --whitespace=error` | exit 0, resulting tree `b2967f8e…` |
| Trunk `e76b85d` versus feature commit, excluding `delivery/` | 0 differing files |
| Base → feature diff | 98 files, all `A` (added), 3,183 insertions; `git diff --check` exit 0 |
| Trunk tree | 219 files, all mode `100644`, no submodule entries |
| `git archive` size | trunk 7,280,640 bytes; feature commit 7,045,120 bytes (limit 8,388,608) |
| `npm run check`, base `2e87b436` | exit 0 — `270 tests passed (270 pass, 0 skipped, 0 todo) in 7 suite(s)` |
| `npm run check`, feature commit | exit 0 — `422 tests passed (422 pass, 0 skipped, 0 todo) in 11 suite(s)` |
| `npm run check`, trunk `e76b85d` | exit 0 — `422 tests passed (422 pass, 0 skipped, 0 todo) in 11 suite(s)` |
| Test names, base versus feature (with multiplicity) | 0 base names missing, 152 added; feature and trunk identical |
| New suites alone | `canonical-records` 99, `canonical-relationships` 29, `canonical-compat` 16, `canonical-conformance` 8 — all pass (152) |

The `EALLOWSCRIPTS` refusal the worker met did not occur in this clean environment; the unmodified `npm run check` passed as is.

I also wrote my own probes against the built feature code (they are not part of the delivery):

- **Behaviour probes, 64 cases**: 61 behaved as the guide says. They cover: the guide's own example validating as a record set; eight malformed identifier spellings rejected; unknown field, wrong or numeric `schemaVersion`, `null` optional, missing or blank required text, empty list, a `__proto__` key and an unsupported `recordType` rejected; `unresolved` accepted and four near-misses rejected; duplicate, escaped-duplicate and nested-duplicate JSON names rejected while the same name in sibling objects is allowed; projection producing a valid Job 1 Artifact Reference and throwing for an unknown length or a non-exact algorithm name; unknown versus zero versus negative length; opaque `artifactId` with spaces and Unicode kept; a frozen input validating and coming back as the same object; a JSON round trip comparing deep-equal; and every record-set finding of section 3.3 on a hand-built case. Predecessor chains of 30,000 revisions and derivation chains of 20,000 artifacts validate in under half a second without stack overflow. The 3 remaining cases are the number-spelling behaviour in section 8.1.
- **Schema agreement**: I compiled the five schemas with a separate Ajv instance and compared it with the runtime validators over the 59 single-record fixtures. 54 verdicts are identical; the other 5 pass the schema and are rejected by a rule the schema's `$comment` documents (self-predecessor ×4, repeated algorithm ×1). No unexpected disagreement. All 18 set fixtures and all 4 decoder fixtures behave as their folder says.
- **Job 1 fixtures**: all 42 behave as before (references 5 valid / 10 invalid, results 13 valid / 14 invalid). For 9 of the 13 valid results I could build a matching Artifact Record; each was accepted for that record and refused with `record-mismatch` for a record with another `artifactId`. The other 4 carry an expectation my reconstructed record could not hold, so they were not exercised.
- **Emitted declarations**: a strict TypeScript consumer of `dist/contracts/canonical/index.d.ts` compiles for valid uses (including assigning the projection to Job 1's `ArtifactReference`) and fails to compile for: a model id used as a version id, a missing or `null` `modelId`, `schemaVersion: "2"`, an Artifact Record used as an Artifact Reference, a `derived` artifact with no parent, an empty `fingerprints` list, and a membership without `status`.

Limits of this verification: it was done by the orchestrating seat, not by a separate reviewing item; no hosted CI ran (the branch is not pushed, so `azure-pipelines.yml` has not run on it); and the fault-injection run described in section 9 was not repeated on the final code.

## 7. Goal requirements against what landed

| Requirement | Where it is met | Status |
| --- | --- | --- |
| Inspect the repository and Job 1 first; treat merged code as the source of truth | Results `tessera-main-baseline/main-job1`, `tessera-job2-readiness/canonical-plan`, `tessera-job2-readiness/check-plan`, all pinned to `2e87b436` | Done |
| Model identity and model record | `ModelRecord`, `modelId` | Done |
| Artifact identity and metadata | `ArtifactRecord` | Done |
| Model version / revision identity | `ModelVersionRecord`, `revisionId` / `previousRevisionId` on every record | Done |
| Relationships between models, versions and artifacts | version → model, artifact ↔ version memberships, artifact → artifact derivation, `validateRecordSet` | Done, except typed model-to-model lineage (section 8.2) |
| Source and provenance references | `SourceRecord`, `sources`, `acquisitions`, per-edge `sourceId` and `status` | Done at reference level (section 8.2) |
| Stable identifiers and explicit versioning rules | Sections 3.2 and 3.6; `docs/contracts/records.md` | Done |
| Model identity distinct from artifact identity and file integrity | Separate id families; findings never stored in records | Done |
| Reuse Job 1's Artifact Reference and Verification Result | `projectArtifactReference`, `validateVerificationResultFor`, shared types and schema `$ref` | Done |
| Versioned TypeScript types and JSON Schemas; required versus optional; serialization | `records.ts`, five `*.v1.schema.json`, `json.ts` | Done |
| Canonical identifier formats and normalization rules | One accepted spelling; nothing normalized | Done |
| Compatibility and schema-evolution rules | Guide section "Compatibility policy" | Done |
| Invalid or ambiguous records rejected, not silently normalized | Closed schemas, duplicate-name decoder, `ambiguous-model`, `duplicate-id` | Done, with the observation in section 8.1 |
| Independent of database, API framework, storage provider, blockchain | Imports are `node:fs` and Ajv only | Done |
| Tests: valid and invalid records; identifiers; relationships; schema and round trips; missing, malformed, unsupported fields; Job 1 compatibility | Four suites, 152 tests, 81 fixtures; all 270 Job 1 tests retained | Done |
| Concise documentation of records, fields, identity rules, compatibility | `docs/contracts/records.md`; no new architecture document | Done |
| Dedicated feature branch based on current `main` | `feature/job2-canonical-records` at `ad597a24…`, parent `2e87b436…` | Done as a bundle and patch; **not published on your repository** |
| Run tests, type checks, build checks | Section 6 | Done |
| Report changed files, decisions, test results, unresolved issues | This report | Done |
| Do not merge into `main` without approval | Upstream untouched | Respected |

## 8. Open decisions, gaps and limits

### 8.1 Observation for your decision: alternate spellings of `byteLength`

`decodeRecordJson` inherits Job 1's number handling for `byteLength`. Job 1's rule rejects a token that is not an exact nonnegative safe integer *by value*, so `3.5`, `03` and `9007199254740993` throw. But a different spelling of an exact integer is accepted:

| Token in the JSON text | Decoded | Validates | Re-encoded |
| --- | --- | --- | --- |
| `3.0`, `3e0` | `3` | yes | `3` |
| `1E1` | `10` | yes | `10` |
| `-0` | negative zero | yes | `0` |

The value is never changed, so nothing is ambiguous, and Job 1's `decodeContractJson` behaves identically on the same tokens (I ran both). Still, the text does not round-trip byte for byte, and `-0` passing as a size is odd. This was not introduced by Job 2 and Job 1 was deliberately left alone. If you want one spelling only, it is a small rule in the Job 2 decoder (or in Job 1's, which would be a Job 1 behaviour change). It matters little while v1 defines no canonical byte form.

### 8.2 Architecture items not in v1

These are omissions by design, to keep the job minimal and inside its boundaries; each would need a new `schemaVersion` or a new record type once published.

- **Typed model-to-model lineage** (fork, fine-tune, adapter-of, merge-of, continuation; canonical data contracts §5.5 item 9) and version-to-version lineage. v1 has no field for them.
- **Release Assertion, Manifest, Completeness Assessment, Transformation Record and Artifact Occurrence** as records of their own (§5.3). v1 carries only references: `published-at` sources, attributed memberships, `derivedFrom` edges and opaque `acquisitions`.
- **Source Record detail** that §12.3 says a source should distinguish: verified versus asserted identity, control evidence, affiliations, validity period, attribution confidence, disclosure restrictions. v1 has type, asserted name, description and opaque location.
- **Evidence-layer relationship types** of §12.4 (`measured-by`, `verified-against`, `supports`, `contradicts`, `supersedes` and the rest). v1 has five source relations plus the derivation edge.
- **Fingerprint method parameters.** Job 1's `ContentFingerprint` is `{ algorithm, digest }` and is reused unchanged.
- **Assessment status of `mediaType` / `format`** is expressible only through record-level `sources`, not per field.
- **Timestamps and change reasons** on revisions. None are recorded; revision order comes only from `previousRevisionId`.
- **Artifacts with no known fingerprint** cannot be recorded.
- **Canonical byte serialization or record hashing.** Not defined.

### 8.3 Limits to keep in mind

- Uniqueness and reference checks cover the supplied set only. There is no registry, so two parties can still mint the same identifier or publish two records under one `revisionId`; a validator sees only what it is given, and an in-place edit of a published revision cannot be detected without both copies.
- Callers must bound the size of untrusted input themselves.
- `SourceRecord.location` is opaque text; validation cannot tell whether someone put a secret in it.
- The package has no `exports` map and Job 1's index does not re-export the new module, so the import path is the submodule path. Changing that touches Job 1 files or `package.json`, which this job left alone.
- The identifier syntax (UUIDv4 URNs) is a choice this job made where the architecture left the question open. If you prefer another scheme, decide before any record is published.

### 8.4 Not done

- The branch is not pushed to `khaed1/Tessera` and no pull request exists; the network's workers do not write to your repository.
- No hosted CI run.
- No second, independent contributor reviewed the final code. The only repeat of the checks is the one in section 6.2.

The implementing worker's result lists no unresolved issues of its own beyond two limitations (acquisition targets are external and unchecked; its environment needed the npm launcher workaround).

## 9. How the work was run, and the results this report rests on

Seven items were used out of a budget of fifty, across five planning episodes.

| # | Batch / item | Kind | What it produced | Outcome |
| --- | --- | --- | --- | --- |
| 1 | `tessera-main-baseline/main-job1` | research | Pinned `main` at `2e87b436`, confirmed Job 1 (PR #1) merged, inventoried Job 1 contracts and the governing architecture sections | Accepted. The plane's source check flagged this result without giving a reason; its facts were re-checked against the Git tree and by the two items below |
| 2 | `tessera-job2-readiness/canonical-plan` | research | A minimal design proposal for the record families, identifiers and evolution rules | Accepted (used as design evidence, not copied field for field) |
| 3 | `tessera-job2-readiness/check-plan` | research | Reproduced the Job 1 baseline: 117 files, nine vendored packages, 270 tests passing offline; test matrix and delivery plan | Accepted |
| 4 | `tessera-import-main/job1-tree` | code | Imported the pinned tree into the trunk; 117 of 117 blobs match; baseline check 270 passed | Merged as `640c777` |
| 5 | `tessera-canonical-implementation/records` | code | Nothing: the item stopped, reporting status `blocked` with no files changed | Accepted, nothing to merge |
| 6 | `tessera-job2-records/records` | code | First Job 2 candidate (feature commit `24b3dd5a…`, 413 tests) and first delivery files | Merged as `9c7d760` |
| 7 | `tessera-job2-conformance-release/release` | code | Repairs against the architecture, conformance suite, rebuilt delivery (feature commit `ad597a24…`, 422 tests) | Merged as `e76b85d` |

Two things went wrong along the way, both in orchestration rather than in the code:

- In episode 2 a second code wave was requested while the import wave was still merging and was refused, which cost one episode.
- Item 5 stopped because my brief told it to halt on any mismatch with upstream, and it compared commit ids. The trunk's commit id differs from upstream's by design (same tree, different history). The repository was fine; the next brief compared trees instead.

Between items 6 and 7 I reviewed the first candidate against the architecture documents and found it could not express states the architecture requires: an explicitly unresolved model for a version (§5.5 item 2); separately attributable membership claims (§5.4 item 6, §12.4); derivation status, limitations and conflicts, acquisition references and disclosure classification (§5.6). Item 7 added exactly those, revised types, schemas, fixtures and guide together, and rebuilt the single feature commit. Because nothing had been published, the candidate was revised in place rather than versioned; the superseded commit `24b3dd5a…` and its 413-test result describe the earlier candidate only.

The worker of item 6 reported injecting 21 deliberate faults into the built code and schemas, with the new tests catching 20 at first and the last after one test was strengthened. That experiment was reported by the worker, was not repeated by me, and predates the item 7 changes.

All seven handed result files matched their recorded SHA-256 values when read for this write-up.

## 10. Boundaries respected

Not implemented, as the goal instructs: database or persistence; authorization, permissions or operation history; discovery, CLI inspect, intake or admission workflows; storage providers, networking or Hub integration; blockchain or smart contracts. `previousRevisionId` links revisions of a record but is not an operation-history service, and `disclosureClassification` is a label, not an access control. No new architecture document was written; the only new document is the field guide `docs/contracts/records.md`.
