# Tessera — initial implementation assessment and handoff

**Repository:** https://github.com/khaed1/Tessera · **Branch:** `main` (the only public ref) · **Commit:** `3fd6badd8508c5532fce4f53a2affab834890eda` · **Observed:** 2026-12-22

## Bottom line

- **The repository is a design specification only.** At the assessed commit it holds nine Markdown files and nothing else: no source code, no schema files, no package manifest or lockfile, no build or deployment configuration, no CI, no fixtures, no mocks and no tests.
- **All five first-release workflows are missing.** None is implemented, partially implemented or broken, because there is no code to be any of those.
- **No test was run, because none exists.** There are zero tests and no test command, so there are no pass or fail results to report.
- **The design is detailed enough to build against.** Scope, domain ownership, the eight hard gates and the five workflow paths are written down. The technology stack is recommended but not yet authorized, and several documents disagree on points listed in section 7.
- **Recommended first task:** a reproducible toolchain plus an offline exact-artifact verifier built on a subset of Contract 1 (section 10). Every workflow depends on it and it needs none of the open decisions.

This goal built no code. There is no trunk repository or trunk commit to name; the only repository involved is the one assessed above, which was read and never modified.

### How to read this report

Each statement carries one of four labels.

| Label | Meaning |
|---|---|
| **[V]** | Verified fact: observed directly in the repository at the pinned commit. |
| **[D]** | Documented requirement: the pinned documents say this. It describes intended behavior, not working behavior. |
| **[A]** | Assumption or interpretation made by this assessment. |
| **[R]** | Recommendation. |

Citations take the form `B:513-532`, meaning lines 513–532 of document B at the pinned commit. To open one, append `#L513-L532` to the file link in the table below. The base for every link is `https://github.com/khaed1/Tessera/blob/3fd6badd8508c5532fce4f53a2affab834890eda/docs/`.

| Key | File (under `docs/`) | Lines | Bytes |
|---|---|---|---|
| B | [architecture/architecture-baseline.md](https://github.com/khaed1/Tessera/blob/3fd6badd8508c5532fce4f53a2affab834890eda/docs/architecture/architecture-baseline.md) | 2,795 | 248,974 |
| C | [architecture/canonical-data-contracts-and-domain-interface-specifications.md](https://github.com/khaed1/Tessera/blob/3fd6badd8508c5532fce4f53a2affab834890eda/docs/architecture/canonical-data-contracts-and-domain-interface-specifications.md) | 2,848 | 195,349 |
| D | [architecture/domain-responsibility-and-interface-map.md](https://github.com/khaed1/Tessera/blob/3fd6badd8508c5532fce4f53a2affab834890eda/docs/architecture/domain-responsibility-and-interface-map.md) | 657 | 37,989 |
| L | [architecture/logical-data-model-and-lifecycle-state-machines.md](https://github.com/khaed1/Tessera/blob/3fd6badd8508c5532fce4f53a2affab834890eda/docs/architecture/logical-data-model-and-lifecycle-state-machines.md) | 741 | 38,002 |
| R | [architecture/requirements-taxonomy-and-traceability.md](https://github.com/khaed1/Tessera/blob/3fd6badd8508c5532fce4f53a2affab834890eda/docs/architecture/requirements-taxonomy-and-traceability.md) | 449 | 56,206 |
| Z | [architecture/system-context-and-trust-boundary-model.md](https://github.com/khaed1/Tessera/blob/3fd6badd8508c5532fce4f53a2affab834890eda/docs/architecture/system-context-and-trust-boundary-model.md) | 412 | 30,322 |
| T | [architecture/threat-model-and-failure-analysis.md](https://github.com/khaed1/Tessera/blob/3fd6badd8508c5532fce4f53a2affab834890eda/docs/architecture/threat-model-and-failure-analysis.md) | 849 | 58,729 |
| S | [strategy/core-archive-and-preservation-strategy.md](https://github.com/khaed1/Tessera/blob/3fd6badd8508c5532fce4f53a2affab834890eda/docs/strategy/core-archive-and-preservation-strategy.md) | 2,975 | 500,619 |
| P | [strategy/PRODUCT_DIRECTION_AND_PRESERVATION_ECONOMICS.md](https://github.com/khaed1/Tessera/blob/3fd6badd8508c5532fce4f53a2affab834890eda/docs/strategy/PRODUCT_DIRECTION_AND_PRESERVATION_ECONOMICS.md) | 212 | 15,393 |

Domain codes used throughout come from D:37 onward and B §13.2: D-01 Core Archive, D-02 Intake, D-03 Identity and Verification, D-04 Storage and Retrieval, D-05 Protocol, D-06 Discovery and Indexing, D-07 Hub, CLI and clients, D-08 Security and Authorization, D-09 Evidence, D-10 Execution, D-11 Governance, D-12 Economics.

---

## 1. Evidence base

Twelve worker results fed this report. All twelve cite the same commit.

| Result | What it covered | How it is used here |
|---|---|---|
| `snapshot/revision` | Default branch, commit, tree, document index | Map only (flagged by the source check; see below) |
| `evidence/tests` | Test inventory and run record, from a fresh clone | Primary source for sections 2 and 5 |
| `evidence/engineering` | Tooling, dependencies, CI, contributor path, integration risks | Primary source for sections 2, 3 and 6 |
| `evidence/decisions` | Decision status and documentary conflicts | Primary source for sections 7 and 8 |
| `evidence/trust` | Threat model against domains and controls | Primary source for section 7 |
| `evidence/contracts` | Data model and six contracts against code | Map only (flagged by the source check; see below) |
| `evidence/discovery`, `evidence/retrieval`, `evidence/submission`, `evidence/admission`, `evidence/preservation` | One workflow each, traced end to end | Primary sources for section 4 |
| `handoff/sequence` | Dependency order and first ticket, from all ten evidence reports | Primary source for sections 9 and 10 |

**Two results were flagged by the plane's source check, with no reason given:** `snapshot/revision` and `evidence/contracts`. They are used as maps, and the claims taken from them were checked independently:

- The snapshot's commit, single head and nine-file tree were re-observed at write-up (next paragraph) and independently by `evidence/tests`, `evidence/engineering` and `evidence/submission`.
- The six contract start lines from `evidence/contracts` (C:161, C:526, C:1020, C:1593, C:2124, C:2739) were re-read and are correct.
- One proposal in `evidence/contracts` is **not** adopted: that byte-identical artifacts from different sources should resolve to one artifact identity. Contract 1 keeps byte equivalence, identity and source occurrence separate (C §5.4, heading at C:208; case table C:430-432).

**Re-checked while writing this report (2026-12-22), directly against the public repository:**

- `git ls-remote` returns only `HEAD` and `refs/heads/main`, both at the pinned commit. There are no tags and no other branches.
- The recursive tree for the commit is complete (`truncated: false`): three directories and the nine files in the table above.
- A fresh clone has 303 commits. Every path that ever appears in that history is one of the same nine files, so no code was added and later removed on `main`.
- The first commit is dated 2026-12-21 and the head commit 2026-12-22 ("docs: record consolidated first-release technology recommendation"). The head changed on the day of observation, so a later head may differ from what is assessed here.
- Every line citation in sections 7 and 10, and the quoted lines elsewhere, was re-read at the pinned commit. Other line citations are carried from the named worker result.

Nothing in the repository was executed, because nothing in it is executable.

---

## 2. Repository and technology overview

### What is in the repository

- **[V]** Nine Markdown files: seven under `docs/architecture/` and two under `docs/strategy/`, about 1.18 MB and 11,938 lines in total. The root contains only `docs/`.
- **[V]** No README, CONTRIBUTING file, setup guide, build script or development instructions. A new contributor has no documented install, build, start or test command (`evidence/engineering`, `evidence/tests`).
- **[V]** No `.github/` directory, no submodules, no application or smart-contract source, no machine-readable schema, no migrations, no dependency manifest or lockfile.
- **[V]** One branch and no tags. There is no second tip to compare, so no branch-only work exists.
- **[V]** The baseline's own inventory is older than the tree: B:15 says only the strategy documents were present when it was written. Use the pinned tree, not B §2, for current contents.

### What each document provides

| Requested reading | Document | Role |
|---|---|---|
| Architecture baseline | B | Logical domains, first-product scope (§12), the five workflows (§13.3–13.7), shared rules (§13.8), decision sequence (§14), comparison packs (§15–21) |
| Requirements taxonomy | R | Requirement IDs with priorities and verification approach (§6), domain dependencies (§8), verification layers (§10), technology recommendation (§13) |
| Domain responsibility map | D | Twelve domains, their operations, authority and invariants (§3–7), requirement traceability (§8) |
| Threat model | T, with Z | Threat register T-01 onward, controls by domain (T §7), priorities (T §8); trust zones and boundaries TB-01 to TB-10 (Z:211-226) |
| Logical data model | L | Entities, independent status dimensions, lifecycle state machines, validation rules (§9) |
| Canonical data contracts | C | Six contracts: identity and manifest, evidence, admission, preservation and retrieval, discovery, protocol. Each has prose conformance cases |
| Strategy | S, P | Accepted strategic direction, including the Core/Registry split (S:14-21) and Tessera-funded core preservation (P:73-79) |

### Technology

**[V]** No technology is installed, pinned or configured by this tree. The only language present is Markdown.

**[D]** R §13.2 (R:351-380) recommends a first-release stack. It is a recommendation: R:332 says the section "does not authorize implementation".

| Layer | Recommended in R §13 (not present in the tree) |
|---|---|
| Language and runtime | TypeScript on a supported Node.js LTS |
| Clients | React Hub and a scriptable CLI with local verification |
| Server | Modular monolith over HTTP/JSON, Fastify as preferred candidate, OpenAPI 3.1 |
| Records | PostgreSQL for canonical records and derived search; a separate worker process for long operations |
| Portable data | Versioned JSON Schema 2020-12, RFC 8785 canonical JSON, opaque UUIDv4-class record IDs, scoped SHA-256 digests, DSSE/in-toto for attestations |
| Artifact bytes | Streamed separately from JSON; operator filesystem and S3-compatible adapters; IPFS/Kubo as a candidate behind D-04 |

**[D]** Ten implementation-level choices are explicitly left open (R:428-441), including package versions and build tooling, database schema and migration tooling, API routes, the authentication library, the signature profile, the intake isolation mechanism, the storage provider, and numeric service levels.

---

## 3. Current implementation status

| Status class | What falls in it at the pinned commit |
|---|---|
| Implemented | Nothing. |
| Partially implemented | Nothing. |
| Missing | All five workflows end to end; Hub; CLI; API; every domain service; all six contracts as executable schemas; persistence; storage adapters; authorization; tests; CI; contributor setup. |
| Broken | Nothing demonstrable. With no code there is no failing build or defect to report. The documentary conflicts in section 7 are disagreements between documents, not broken behavior. |
| Unverified | Everything outside the tree: the Sepolia contracts the project says are deployed (B:1172), any deployment, issues, pull requests, forks and GitHub Actions history. |
| Specified (design only) | All five workflows, the twelve domains, the six contracts, the lifecycle state machines and the threat controls. |

**[V]** No placeholder, mock or fixture exists, so nothing was at risk of being miscounted as finished work. The conformance cases in B and C are prose lists, not tests.

**[V]** The documents disclaim implementation status themselves: "No implementation status is implied by the presence of a requirement in this document" (R:327), and the threat model is "not a completed security assessment, implementation audit … or proof of deployed controls" (T:849).

Dependency health, code quality, measured test coverage and runtime security controls cannot be assessed: there is no dependency graph, no code and no running system.

---

## 4. Workflow-to-code mapping

**[V]** For every workflow below, code is "none" and tests are "none". The designed path and operation names are **[D]**: they are contract names in the documents, not functions in a codebase.

| # | Workflow | Design source | Designed path | Operations named in the design | Code | Tests | Status |
|---|---|---|---|---|---|---|---|
| 1 | Discover and inspect a model release | B:513-532; Contract 5 (C:2124) | D-07 → D-06 index → owners D-03, D-01, D-04, D-09, D-08 | `SearchRecords`, `ExplainSearchResult`, `GetIndexFreshness`, `ResolveIdentity`, `GetArchiveRecord`, `GetPreservationState` (B:526) | none | none | **Missing** |
| 2 | Retrieve and locally verify an exact artifact | B:534-554; Contracts 1 and 4 (C:1777-1845) | D-07 → D-03 reference → D-08 access → D-04 transfer → local check | `GetManifest`, `ResolveEligibleRetrievalSources`, `AuthorizeRetrieval`, `RetrieveArtifact`, `VerifyArtifactIntegrity` (C:858) | none | none | **Missing** |
| 3 | Submit and validate a model release | B:556-576; Contracts 1–2 | D-07 → D-08 → D-02 intake → D-03 and D-09 → D-01 review queue | `CreateIntake`, `AttachArtifact`, `InspectPackage`, `AssessCompleteness`, `VerifyIntegrityEvidence`, `GetIntakeEvidence` (B:570) | none | none | **Missing** |
| 4 | Curate and record archive admission | B:578-599; Contract 3 (C:1020) | Evidence from D-02, D-03, D-09, D-08 plus D-11 policy → D-01 decision → D-06 projection | `SubmitArchiveCandidate`, `RecordAdmissionDecision`, `CreateArchiveRecord`, `GetArchiveRecord`, `RequestReassessment` | none | none | **Missing** |
| 5 | Preserve, monitor and recover admitted artifacts | B:601-622; Contract 4 (C:1593) | D-01 scope → D-04 plan, adapters, observations → D-03 integrity finding → D-01 and D-06 views | `DefinePreservationScope`, `CreatePreservationPlan`, `RequestStore`, `RequestRecovery`, `GetPreservationStatus` (C:1996) | none | none | **Missing** |

Evidence for the rows, in order: `evidence/discovery`, `evidence/retrieval`, `evidence/submission`, `evidence/admission`, `evidence/preservation`. Each enumerated the full tree and found no entry point, handler, persistence or test at any step.

### What each workflow must guarantee when built

These are the rules an implementer must not lose. All are **[D]**.

**1. Discover and inspect**
- The index is a derived view and never an authority. A missing result does not prove that a model does not exist (C:2155).
- Results show record class, preservation, availability, verification, source and freshness as separate fields (IDX-003, IDX-005 at R:154).
- A Historical Registry record never shows a "held" or "download" indicator (S:21, B:2127).

**2. Retrieve and verify locally**
- Local verification works without a call to the official backend (B:646).
- A finished transfer is never displayed as verified on its own; completion and integrity are separate outcomes (C:1845).
- A digest match shows byte equivalence only. It does not prove authenticity, rights, safety or completeness (C:1791).

**3. Submit and validate**
- Parsing is resource-bounded (SEC-008, R:176) and never executes submitted code (SEC-009, R:177; B:574).
- Finishing intake does not imply admission, distribution or execution permission (L:200).
- Equal bytes from two sources keep two source occurrences (C:430). A missing required component makes the package incomplete, explicitly (C:435).

**4. Curate and admit**
- Only the designated curation authority admits (C:1044), with scope, policy version and rationale recorded.
- Unresolved rights block ordinary download-enabled Core admission; the decision is deferred, declined or explicitly scoped (C:1409).
- A model may have both a Core record and a Registry record, and the two must not be collapsed (C:1145-1149).

**5. Preserve, monitor and recover**
- Declared, observed, integrity-checked and recently retrievable are four distinct states, each with source and freshness (STR-008, P0, R:128).
- A provider receipt lets a copy be declared and nothing more (C:2049).
- An admission decision does not prove that copies are retrievable (C:1178).

Across all five: state changes are authorized by the owning domain at the point of action, carry stable operation references, surface conflicts, append history, and give Hub and CLI equivalent outcomes (B:624-637).

**Model Execution** is deferred from the first release (B:462; OTD-011 at R:411) and the archive must never depend on it (D:570, D:584). No workflow above touches it.

---

## 5. Existing tests and actual results

| Working directory | Command | Exit status | Passed | Failed | Errors | Skipped |
|---|---|---|---|---|---|---|
| repository root | none exists: no test runner, manifest, lockfile or test source | not run | n/a | n/a | n/a | n/a |

- **[V]** Zero tests were discovered. `evidence/tests` cloned the repository and searched tracked paths, and all paths in history, for test, spec, manifest, CI and build-file patterns. The single hit was the contracts document, which matches "spec" in its filename.
- **[V]** Nothing was run, so no result is claimed and no pass is inferred. This is "no suite exists", not "setup failed" and not "tests failed".
- **[V]** There is no CI configuration in the tree or its history.
- **[D]** Verification is planned only as prose: verification layers in R:289-303, the threat verification plan in T §11, and conformance case lists such as C:422-440 (Contract 1), C:2045-2062 (Contract 4) and B:1212-1232 (integrity and signatures).
- Not checked: GitHub Actions run history and branch protection, which live outside git. With no workflow file in history, runs are unlikely, but this was not observed directly.

---

## 6. Critical gaps and blockers

Ranked by how many workflows each one blocks. The gaps are **[V]** (absence observed); the ranking is **[A]**.

| Rank | Gap | Blocks | Why it matters | Evidence |
|---|---|---|---|---|
| 1 | No shared executable contract for artifact identity, manifest and scoped integrity result | All five | Every other record refers to these identifiers. Separate teams would otherwise key records by filename or URL, or merge two source occurrences into one trust claim. | `handoff/sequence`, `evidence/retrieval`, `evidence/engineering` |
| 2 | No reproducible toolchain: no pinned runtime, lockfile, test runner or CI | All five | Contributors cannot build or validate the same thing. The stack itself awaits an owner decision (section 7, conflict 1). | `evidence/engineering`, `evidence/tests` |
| 3 | No preservation-state model | 5, and the status display in 1 | Without the four STR-008 states, a receipt could be shown as custody. This is threat T-04, rated Critical. Conflicts 3 and 4 touch it. | `evidence/trust`, `evidence/preservation` |
| 4 | Intake isolation mechanism undecided (R:437) | 3, then 4 and 5 | A parser that shares write credentials with canonical records could turn a hostile package into an admission bypass (T-01). | `evidence/trust`, `evidence/engineering` |
| 5 | No authorization model and no published admission criteria (C:1570) | 4, and every write | Curator-only admission (T-13) cannot be enforced or tested. | `evidence/admission`, `evidence/trust` |
| 6 | The record class "Core Model Collection or Historical Registry" (L:173) has no executable form | 1, 4, 5 | A Registry entry could be surfaced as downloadable. | `evidence/discovery`, `evidence/contracts` |
| 7 | No durable operation and history store | 3, 4, 5 | Retry-after-timeout, conflict detection and append-only history (B:1355-1365) need it. | `evidence/submission`, `evidence/admission` |
| 8 | Role of the Sepolia contracts unknown | None directly | No addresses or source are in the tree. B:1185 says not to treat chain records as the identity or trust root until reviewed. | `evidence/decisions` |

**Hard blockers for starting work:** only gap 2 needs an owner answer first (which runtime may be used). Gap 1 is the first task. Gaps 3 to 7 block later tasks, not the first one.

---

## 7. Security and architectural inconsistencies

### 7.1 Security posture

**[V]** No security control is implemented. Every control in the threat model is a requirement or design text.

**[D]** The intended boundaries are well defined: ten trust boundaries (Z:211-226) and controls assigned to owning domains (T §7). The workflows cross them as follows (`evidence/trust`): discovery crosses TB-01 and TB-05; retrieval TB-01 to TB-05; submission TB-06, TB-07 and TB-01; curation TB-09; preservation TB-03 and TB-04.

Prospective risks, ranked. These are risks for the coming implementation, not defects found in code. Ranking is **[A]**, following T §8 priorities and then irreversibility.

| Rank | Threat | Workflows | Control the design expects | Open mechanism |
|---|---|---|---|---|
| 1 | T-04 false preservation claims (Critical) | 5, 1 | Four separate custody states with source and freshness; a receipt alone is never proof | How observations are measured |
| 2 | T-03 substitution or identity collision (High); "no silent substitution" is the first P0 priority (T:722) | 2, 3, 5 | Exact-byte check bound to the manifest, performed locally | Identity scheme and integrity profile |
| 3 | T-01 malicious artifact or parser (High) | 3 | Bounded, isolated parsing; no execution of submitted code | Sandbox mechanism (R:437) |
| 4 | T-13 curation authority escalation and T-09 capability misuse (Critical) | 4, all writes | Admission only by the designated curator, with authority context; login alone is not authorization | Capability representation (R:435) |
| 5 | T-02 publisher impersonation or key compromise (Critical) | 3, 1, 2 | Identity, claim, integrity and rights kept separate; key history preserved | Key recovery semantics |
| 6 | T-19 recovery or migration failure (Critical) | 5 | A replacement copy is unverified until checked; lineage recorded; restore drills | Recovery tiers |
| 7 | T-12 evidence laundering; T-07 index poisoning; T-08 deceptive client; T-11 disclosure | 1, 3, 4 | Claim typing and source lineage; index cannot decide admission; Hub/CLI parity; D-08 disclosure rules | Redaction policy (open in S) |

**[V]** At design level the documents do keep visibility, admission and custody apart (S:21, L:200, B:540, B:2127). The risk is in enforcement, which does not exist yet.

### 7.2 Documentary conflicts

Each conflict below was re-read at the pinned commit for this report. Conflicts 1 to 4 should be settled before the code they affect is written. None requires reopening a strategic decision; each needs the owner to confirm which existing text governs.

| # | Conflict | Evidence | Affects | Suggested handling **[R]** |
|---|---|---|---|---|
| 1 | **Is the stack approved?** R:332 calls it recommended and says it "does not authorize implementation". R:443 calls it "the accepted baseline". B:798 keeps decisions open until an evidence-backed record exists, and B:754-765 defines that record. No decision records exist in the tree. | R:332, R:443, B:798 | First task | Owner records one decision in the B:754-765 format. |
| 2 | **Replication at launch.** S:490 requires replication "across multiple independent parties and storage systems". B:645 allows "one or more" adapters; B:622 puts independent multi-operator replication at P2; R:403 sets "no final replication count". | S:490, B:645, B:622, R:403 | Workflow 5 | Make the minimum a policy parameter; owner sets the launch value. Until then, never display "preserved" from a single copy without stating the count. |
| 3 | **When is something "Core"?** S:18 and C:1040 define Core as files Tessera "actually preserves". C:1175 says admitted artifacts are "intended to be preserved", and B:606-607 starts copying after admission. | S:18, C:1040, C:1175, B:606-607 | Workflows 4, 5, 1 | Keep admission, preservation obligation and copy evidence as separate fields, so "admitted, not yet preserved" is an explicit state. |
| 4 | **Who owns preservation status?** D:37, D:66 and L:447 give it to D-01. C:1694 and C:1995-1996 give health and `GetPreservationStatus` to D-04. B:618 splits archive-level status (D-01) from operational records (D-04), but the two state vocabularies differ (L:367 against C:1746-1753). | as cited | Workflow 5, 1 | Follow B:618; publish one mapping from the C:1746-1753 dimensions to the L:367 archive-level states. |
| 5 | **EXE-006 priority.** It is P1 (R:206), and P1 means "First usable product" (R:33), while execution is deferred from the first release (R:411). | R:206, R:33, R:411 | Scoping | Treat EXE-006 as applying only once execution enters scope. |
| 6 | **Status of threat-derived requirements.** L:703 says they "remain proposals". T:761 and T:778 say eleven were added and the matrix is authoritative. D §8 (D:592-609) still lists only the older ranges (for example STR-001–007 and SEC-001–007), so P0 items STR-008, SEC-008 and SEC-009 have no owning domain there. | L:703, T:761, T:778, D:592-609 | Workflows 3, 5 | Assign the eleven to domains; follow R as authoritative. |
| 7 | **Priority of index freshness.** IDX-004 is P2 (R:158), IDX-005 is P1 (R:154), and B:532 lists source and freshness attribution as P0. | as cited | Workflow 1 | Build to the strictest reading (P0) until reconciled. |
| 8 | **Operation names differ.** D uses `SearchModels` (D:235) and `VerifyRetrievedArtifact` (D:167); C uses `SearchRecords` (C:2603) and `VerifyArtifactIntegrity` (C:858). D:66 has `GetPreservationState`, C:1996 has `GetPreservationStatus`, and B:526 mixes the two sets. | as cited | All interfaces | Use C's names in code, since C is the more specific source **[A]**; no document states this precedence. |
| 9 | **Appeal reviewer.** S:239 wants a different reviewer "where operationally feasible". S:312 says "independent reassignment is not required". | S:239, S:312 | Workflow 4 | Owner confirms; not needed before the admission write path. |

Further design-level points, each smaller:

- **Status word "Accepted".** S:235 uses it for external submissions and B:566 uses "accepted-for-review" at intake. Neither is admission; only a D-01 admission decision admits. One shared status vocabulary should separate intake disposition, archive class and custody state (`evidence/trust`).
- **Integrity result words.** C:858 lists match, mismatch, partial, unknown, unverifiable. C:1749 lists not assessed, match, mismatch, partial, inconclusive, invalid reference, unknown. The first task must record which set it emits and how the two map.
- **Stale cross-reference.** T:223 traces T-04 to "STR-001–007", but its key control is STR-008, which was added later.
- **Core/Registry label in the inspection view.** B §13.3 names D-01 only for "archive class/admission" and does not itself say Registry entries must hide retrieval actions. That rule comes from S:21, ARCH-001 and Contract 5, and should be taken from there (`evidence/discovery`).
- **Shorthand in B §19.6.** It lists scope and integrity results under D-04, while Contract 4 assigns scope to D-01 and canonical integrity findings to D-03. Keep canonical ownership with D-01 and D-03 (`evidence/preservation`; not re-read for this report).
- **Withdrawal against append-only history.** S:257 lets contributors delete pending submissions, which needs reconciling with retained evidence for rejected input. S marks this open.
- **Tension, not contradiction.** S:624 states automatic public download after Core admission without qualification; C:1405-1410 adds the rights, legal, privacy and security limits. Follow C.

---

## 8. Implementation constraints from existing decisions

**Settled — do not reopen [D]**

- Core Model Collection and Historical Registry are distinct (S:14-21). Registry entries never imply held or downloadable files.
- Admission to Core is a long-term preservation commitment (S:714), funded by Tessera for the selected core collection only (P:73-79).
- Eight hard gates (R:338-349), summarized:
  1. No mandatory first-party Hub, identity provider, index, storage provider or gateway.
  2. Canonical records stay separate from search projections and provider locations.
  3. Exact artifact integrity is independently verifiable.
  4. Intake is resource-bounded and isolated from privileged control and canonical persistence.
  5. Hub and CLI give equivalent outcomes, and local verification works without the official Hub.
  6. Long operations preserve pending, partial, conflict, timeout, denied, unavailable and failed outcomes.
  7. Records, schemas, evidence and conformance fixtures stay portable.
  8. The Core Archive is independent of execution revenue and of any one storage network.
- The initial Core admission decision rests with the designated curation authority (C:1044).
- The architecture-design phase is closed, apart from narrow amendments for a concrete gap (B:2787-2789).
- A central Audit Log is superseded by layered event records (S:500, S:508).

**Recommended, awaiting authorization:** the stack in section 2 (R:351-380).

**Deferred [D]:** model execution, tokens, DAO voting, dataset binaries, global peer-to-peer sync and consensus, permanence guarantees (B:459-468).

**Open [D]:** the ten items at R:428-441; admission criteria, restricted Core records and partial-package eligibility (C:1570-1577); the role of the Sepolia contracts (B:1170-1185).

---

## 9. Recommended implementation sequence

All of this section is **[R]**. It follows the baseline's own decision order (B:689-704: identity and manifest, then integrity, then client semantics, authorization, intake, persistence and index, storage) and the domain dependencies in R:253-262. It adds no architecture.

| Step | Work | Needs first | Done when |
|---|---|---|---|
| 0 | Owner decision record: may R §13 be used, or which runtime? | — | One record in the B:754-765 format exists |
| 1 | **First task (section 10):** toolchain, lockfile, CI; Contract 1 subset; offline verifier | Step 0 | Section 10 acceptance criteria pass in CI |
| 2 | Shared records and vocabulary: remaining Contract 1 records (model and version identity, manifest, completeness), the Contract 2 finding envelope, one status vocabulary separating intake disposition, archive class and the four custody states, and the common request/response envelope with operation references | Step 1 | Schemas and fixtures cover the Contract 1 cases at C:428-440; conflict 8 names fixed |
| 3 | Write foundations: authorization at the owning domain, durable operations and append-only history, persistence | Step 2; decisions on R:433-435 | Replay returns the known result, changed input conflicts, history survives restart (B:1355-1365) |
| 4 | Workflow 1, read side: derived index and CLI `search`/`inspect`, then Hub views | Step 2 (fixture records suffice) | Registry record shows no download; empty result is not "absent"; stale fields labelled |
| 5 | Workflow 3: bounded, isolated intake through to a persisted disposition | Steps 2, 3; isolation decision (R:437) | Malformed or oversized package is rejected, nothing is executed, nothing is admitted |
| 6 | Workflow 4: `RecordAdmissionDecision`, archive records, reassessment | Step 5; step 3; admission criteria (C:1570) | Curator-only decision persisted and read back; Core and Registry records stay separate |
| 7 | Workflow 5: Core scope → store → read back → verify → monitor → recover | Step 6; step 1 verifier; conflicts 2–4 | Receipt yields "declared" only; corrupt copy fails; restore from a survivor is re-verified with lineage |
| 8 | Workflow 2 complete: authorized source selection and transfer around the step 1 verifier; Hub/CLI parity; provider-outage and restore drills | Steps 3, 7 | Retrieval and integrity recorded separately; alternative source used without a central gateway |

### Which workstreams can run independently

| Workstream | Can start | Shared interface or earlier output it needs |
|---|---|---|
| Toolchain and offline verifier (step 1) | Now, after step 0 | None beyond the documents |
| Hostile-package fixtures for intake | Now | None; they become inputs to step 5 |
| Provider-loss and recovery drill scenarios | Now | None; they become inputs to step 7 |
| Client status examples and wording (Hub and CLI) | Now | None; finalised against the step 2 vocabulary |
| Assigning the eleven unmapped requirements; reconciling names (conflicts 6, 8) | Now | Owner confirmation only |
| Discovery read side (step 4) | After step 2 | Identity and record-class schemas; can use fixture records, so it does not wait for writes |
| Storage adapter (store, read back) | After step 2 | Artifact reference and integrity result; reuses the step 1 verifier |
| Intake (step 5) | After steps 2 and 3 | Manifest, finding envelope, authorization, operation references |
| Admission (step 6) | Not independent | Real intake dispositions and findings from step 5 |
| Preservation (step 7) | Not independent | A committed Core scope from step 6 |

Steps 4 and 5, and the storage adapter, can proceed in parallel once step 2 is stable. Steps 5 → 6 → 7 are strictly sequential, because each consumes the previous step's records.

---

## 10. Proposed first implementation task

**Title:** Reproducible toolchain and offline exact-artifact verifier (Contract 1 subset).

All of this section is **[R]**. File locations are proposals, because the tree has no existing paths or symbols to extend.

### Why this task first

- It closes gaps 1 and 2, which block all five workflows.
- It is the overlap of three independent proposals (`evidence/contracts`, `evidence/engineering`, `evidence/retrieval`), and `handoff/sequence` selected it after comparing all seven candidate first tasks.
- It implements the first P0 security priority, "no silent substitution" (T:722).
- It needs no network, Hub, database or provider, and none of conflicts 2 to 4.
- It serves both defining principles: preservation later reuses this verifier instead of trusting a provider receipt, and verification works without any Tessera-operated service (B:646, hard gate 5 at R:344).

### Prerequisite

The owner confirms the runtime (conflict 1). If R §13 is confirmed, use TypeScript on a Node.js LTS release and JSON Schema 2020-12.

### Scope

1. Package manifest, committed lockfile, pinned runtime version, test runner, and a README with exact install, build and test commands.
2. A CI workflow that runs install, type check, build and test on every change.
3. A versioned schema for an **artifact reference**, carrying: schema version; opaque artifact and version identifiers (not a filename or URL); digest algorithm; digest; byte scope (whole artifact or one named component); expected byte length or an explicit "unknown"; who asserted the reference and when; limitations.
4. A versioned schema for the **verification result**, carrying the fields C:1781-1789 require: identity, reference and method, byte scope, bytes actually checked, result, limitations, time and tool context.
5. A pure verify function, and a CLI `verify` command with human-readable and JSON output.
6. A committed fixture set that drives the tests.

### Out of scope

Network retrieval, Hub, API, database, signatures and attestations, authorization, intake, admission, Core/Registry logic, preservation states and execution. No mock may be presented as retrieval.

### Acceptance criteria

| # | Criterion | Basis |
|---|---|---|
| AC-1 | From a fresh clone, the documented commands complete a locked install, type check, build and test. CI runs the same commands and passes. | Gap 2; TB-10 |
| AC-2 | The test suite passes with network access disabled. Verification needs no Hub, account, database or provider. | B:646, R:344 |
| AC-3 | Both schemas are published with a version. Valid fixtures validate; fixtures with a missing identifier, missing algorithm, malformed digest or missing scope are rejected with a stated reason. | R:346 |
| AC-4 | **Match.** A local file whose bytes equal the reference returns `match`, exit status 0, scope and bytes checked. The output states that no authenticity, rights, safety or completeness claim follows. | B:1216, C:1791 |
| AC-5 | **Mismatch.** The same file with one byte changed (same length) returns `mismatch` and a non-zero exit. The expected reference is reported unchanged. The word "verified" does not appear. | B:1216, C:439 |
| AC-6 | **Partial.** A truncated file with a known expected length returns `partial`, with bytes checked and bytes expected. It never returns `match`. | C:1795-1798, C:440 |
| AC-7 | **Unverifiable.** A missing reference or an unsupported algorithm returns `unverifiable`. The verifier never silently falls back to another algorithm or reference. | C:858 |
| AC-8 | **Scope.** A package-level digest offered for a component file is refused as a scope mismatch, not compared. | B:1217 |
| AC-9 | **Identity cases.** Same bytes from two sources keep two occurrence entries while byte equivalence is reported. Same filename with different bytes gives distinct fingerprints. Same bytes under a different filename or location give the same result. | C:430, C:431, C:432 |
| AC-10 | **Parity.** For every fixture, the JSON output validates against the result schema and the human output states the same result, scope and limitations. | B:636 |
| AC-11 | Only `match` exits 0. Each other result has its own documented non-zero exit status. | C:1845 |
| AC-12 | The verifier reads the file as a stream with bounded memory, shown by a fixture larger than the read buffer. | SEC-008, R:176 |
| AC-13 | A short note records the narrow choices made (runtime version, test runner, schema validator, and which integrity result vocabulary is emitted and how it maps between C:858 and C:1749). | B:754-765 |

**Done when** AC-1 to AC-13 pass in CI on one commit, and a reviewer reproduces AC-1 from a clean checkout.

**What passing does not establish:** nothing about network retrieval, authorization, publisher authenticity, rights, intake safety, admission or preservation. Those remain missing.

### Tasks that follow

1. Step 2 of section 9: remaining Contract 1 records and the shared status vocabulary, with the rest of the C:428-440 cases as fixtures.
2. A fixture-driven test of the preservation-state model (`evidence/trust`): a receipt yields "declared" only; a copy becomes "integrity-checked" only after retrieved bytes match; observations go stale past a freshness threshold; a Registry record exposes no custody state; deleting a copy adds an observation without rewriting history.
3. Read-only CLI `inspect` over local fixture records, showing record class and the separate status fields.

---

## 11. Decisions needed from the owner

| # | Question | Needed before |
|---|---|---|
| 1 | Is R §13 approved for implementation, or which runtime should be used? | First task |
| 2 | What minimum number of independent copies must exist before an item is shown as preserved? | Workflow 5 |
| 3 | May rights-restricted items enter Core, or only the Historical Registry? (open at C:1574) | Workflow 4 |
| 4 | Do the Sepolia contracts matter to the first release? If so, where are their addresses and source? | Any on-chain work |
| 5 | Which package format and resource limits apply first at intake, and which isolation mechanism? | Workflow 3 |
| 6 | Which published admission criteria version and reviewer rules apply? | Workflow 4 |

---

## 12. Limits of this assessment

- **Scope is one commit of one public repository.** Issues, pull requests, forks, tags that may have been deleted, GitHub Actions history, deployments and the Sepolia contracts were not inspected. The project's statement that contracts are deployed on Sepolia (B:1172) is unverified.
- **The head changed on the day of observation.** Anything pushed after `3fd6bad` is not covered.
- **Static only.** No code was run, because none exists. No statement here describes runtime behavior.
- **Not every document was read in full by every worker.** `evidence/decisions` read R and P in full and the other documents by relevant section; `evidence/trust` did not read the contracts line by line; `evidence/discovery` read long documents in segments and cites section numbers. The 500 KB strategy document S was read by section, not end to end.
- **Line citations.** Those in sections 7 and 10 and all quoted lines were re-read for this report. Others are carried from the worker result named beside them.
- **Two flagged worker results** were used only as maps, as described in section 1.
- **Requirement-to-workflow mapping** in `evidence/decisions` is that review's own mapping; the documents trace requirements to domains (D:592-609), not to workflows.
