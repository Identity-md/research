# Tessera Job 6 — Archive Admission

**Release on hold · `ready=false`**

The pinned work contains record validation, collection authorization, verified intake reads, decision gates and storage helpers. **There is no admission operation that uses them together.** A caller cannot submit a candidate, record current access and commit an authorized decision through a complete service. The latest full offline run passed 2,051 of 2,052 tests. The one failure also occurred on the unmodified base. All successful live PostgreSQL runs exercised that base alone.

There is no frozen product commit, release package or independent final review in this handoff. The internal append helper relies on its caller to check authority and current evidence. Exposing it directly as a decision API would omit those checks.

## Verified source

| Object | Identity and evidence |
| --- | --- |
| [khaed1/Tessera base commit][base] | `041155b02966ef9fd45548c729a893211d680340`. GitHub's `refs/heads/main` matched at verification. |
| [Base tree][base-tree] | `35bcdf9966b84b0db7e899870f8592387299f377` · 490 files |
| Goal repository | `https://github.com/identity-md-launches/goal-3943-tessera-job-6.git` |
| [Trunk commit from goal.json][trunk] | `3a046f3e94b17fdabca11180d2457cbc52837a8b` · tree `fb569a97f82672c5e62fde54b9aedd2c3f29db1c` |
| Actual trunk parent | `2b9955119216cbbcfbc8a18535e41f4847ee5142` · the store change in the separate goal history |
| Reconstructed partial source | Tree `8a55a16a0813266f0831651023d6a5e122908c4a` · 505 files. This comparison tree has no release commit attached. |

I verified the commit and tree IDs against GitHub, then recomputed both Git trees in memory from the pinned source archives, including file modes. To reproduce the comparison tree, start with the [base files][base-files] and overlay the full files under `src/`, `schemas/` and `test/` from the [pinned trunk archive][overlay-files] at the same relative paths. Preserve all other base files. Of 30 trunk files, 24 belong to the product and six are [delivery tools][tools]. The product adds 15 files and replaces nine. All six admission test files are new. No existing tests, package files or configuration changed.

**Evidence cutoff.** All 17 supplied result files matched their SHA-256 pins. The result IDs below identify items in `goal.json` → `handed`. The last batch, `admission-complete-v5`, was unsettled. Its board records two landed targets (`support`, `store`), one checking (`private-gate`) and 27 waiting with zero runs, beginning with `archive-discovery`. The [trunk commit diff][private-diff] already contains the six private-gate file changes. The worker reported success for its target check, while the separate board check was pending. The source analysis includes those files.

The earlier `b04-writer`, `b04-projection`, `b05-store` and `b05-private-gate` workers compared the goal overlay's HEAD with the Tessera base and stopped without code changes or test runs. The writer wave had nothing to merge. Later store and private work is visible in `b07-store` and `b07-private-gate`. The planned `src/persistence/admission-operations.ts` is absent. Under `src/admission/` only `gates.ts` and `intake.ts` exist. Curation, decision and projection services are still missing.

## What the code implements

The reference is [Contract 3 §§28–43][contract]. The distinctions below matter because a well-formed decision can still lack authorization, current evidence or a committed operation.

| Area | Behavior present in the source | Boundary |
| --- | --- | --- |
| Collections and policy | [Authorization][authz] requires a separate grant for each of `admission.submit`, `admission.decide` and `access.determine` in one collection. Missing authority denies access. Submission can be granted to a non-curator. Deciding and determining also require local curatorship, limited to the designated authority for Tessera Core. Clause statements and policy versions are data. | The host configures the authority. No service rechecks grants against the affected collection, current policy and transaction time. See `b01-authority`, `b01-records`. |
| Records and history | [Nine record types][types] cover policy, candidate, assessment, review, decision, access determination, reassessment and the two archive classes. Only policies and candidates can be revised. Decisions carry authority, candidate and policy pins, rationale, evidence, uncertainty, conflicts, conditions, disclosure and time. [Local rules][rules] check clauses, recusal, links and conflict evidence. | A recorded actor or replacement has no authority merely by appearing in a record. Publication, assessment, review, reassignment and reconsideration workflows are missing. See `b01-records`. |
| Intake | [readAdmissionIntake][intake] uses public discovery and operation receipt verification. The [public read][discovery] expands v2 through `readParts`. It checks the ordered parts, manifest pins and later public Findings. An unavailable or corrupt part fails verification. A missing component remains an explicit entry fact. | Core still needs a writer to obtain this evidence inside the transaction. A raw store row or caller-supplied facts cannot establish verification. Registry can proceed without intake. See `b01-intake`, `b05-gates`. |
| D-08 | [Determinations][access] record `allowed`, `restricted`, `denied` or `unknown` for public download. An allowance requires grounds, a statement and evidence. A bare link is insufficient. The [Core gate][core-gate] requires `allowed` for the exact scope, collection and pinned determination revision. Otherwise the available alternatives include deferral, decline and Registry. | No authorized operation issues determinations or resolves the latest one for a scope. Security and privacy restrictions belong here. The code makes no licence judgment and grants no redistribution, mirroring, modification or execution right. See `b01-records`, `b05-gates`. |
| Persistence | [appendAdmissionRecords][store] computes record hashes and checks subject history, same-collection links, policy and entry references, and reciprocal decision/archive pins. Both memory and PostgreSQL adapters place admission rows in the existing revision sequence. Generic writes refuse admission rows. | This internal function writes supplied records. Its caller owns authorization, evidence, events, receipt, replay and conflict handling. See `b07-store`. |
| Withheld Findings | [Private evidence helpers][private] derive facts from held seals, include later releases and can retain withheld citations by decision revision. The [migration change][migrations] restores the original intake track and four-column seal table. A separate admission track creates evidence storage on first use. | The caller must supply a writer transaction, authorize any private read and record evidence before the operation receipt. A missed call is undetectable by the store. See `b01-private-findings`, corrected by `b07-private-gate`. |

### Eight outcomes

The [record definitions][outcomes], [gate tests][gate-tests] and [store checks][links] establish the following constraints on supplied records. None of these rows has a complete service-level write test. The validators reject bare `accepted`, `approved` and `rejected` labels.

| Outcome | Archive effect required alongside the decision |
| --- | --- |
| `core` | One Core record pins the intake and exact manifest entries or the verified complete multipart scope. It records the public-download consequence for that scope with no second approval. |
| `registry` | One historical record states file limitations and `retained: false`. No file possession or download is implied. |
| `both` | Two distinct, reciprocally linked records with separate scopes. The implementation models them as two archive classes under a single collection ID. This does not authorize a write into another collection. |
| `partial` | One Core record lists present inclusions and all exclusions. A `permits-partial` clause and an `excludes-entries` clause for each omission are required. Missing entries cannot be included. |
| `deferred` | No archive record. The request remains open with explicit conditions. |
| `declined` | No archive record. Reconsideration remains possible. |
| `withdrawn` | No archive record. Only the submitting actor may withdraw the request using `admission.submit`. |
| `superseded` | Pin the prior decision and apply the replacement outcome's gates and archive effects. The model keeps the earlier decision and excludes withdrawal as a curator's replacement. |

Admission carries no assurance of safety, preservation, availability or ownership. Keeping intake history discoverable after each outcome is still unverified. Artifact storage, replication, retrieval, voting, tokens and scoring are outside this delivery.

## Open issues by severity

**Independent final review is outstanding.** Neither `final-review-authority` nor `final-review-persistence` ran. There is no reviewed product SHA, non-authorship declaration or independent finding count at any severity. The following priorities come from the supplied results and inspection of the partial source. They are separate from that required review.

### High — No atomic, authorized decision operation

[The append path][append] compares heads by record subject. Two different decision IDs for one candidate have different subjects. A check on those IDs alone cannot select one winner from two competing decisions against the same prior outcome. The [race test][race] starts two updates to the same **policy revision**. The [private test helper][receipt] builds receipts and events itself.

The missing writer must resolve each operation reference against the same actor and request before rejecting stale state. A matching retry after a lost commit reply must return the original result. Conflicting reuse must fail. For a fresh operation, one serialized transaction must recheck authority, policy, candidate and prior decision, obtain the verified intake and current D-08 evidence required by the outcome, then append the decision, any archive rows and private evidence, a receipt and one event per revision. A failure anywhere must roll back all of them. There is no end-to-end evidence for these guarantees.

### High — Current access can diverge from the supplied determination

Consider an allowed determination followed by a denial for the same entries. The [pure gate][core-gate] sees only the determination passed to it. Supplying the old allowance still satisfies its access comparison. [Store link checks][links] can validate a predecessor's scope, but cannot establish that it remains current. Both the decision operation and the public view need the latest determination. Historical Core records must retain their original pin.

### High — A public exception can mask a separate sealed coverage gap

The [private reader][private] combines public and sealed incomplete coverage into one boolean. The [gate][coverage] initializes `missingGap` from `privateFacts?.incompleteCoverage && !gaps.size`, then iterates only published Findings. Compare two intakes with the same permitted public gap. Add a separate sealed incomplete-coverage summary to one. Both still produce `true` and the same public gap list. The gate has no way to demand a clause for the extra gap. With only a sealed gap it refuses, even if a private exception would be applicable.

Each gap needs its own policy justification and must remain marked incomplete. Withheld justifications must stay private. Security observations alone do not veto admission. The gate requires every published observation to be cited for Core, and the private helper can retain withheld citations. No production caller guarantees that both sets are recorded. The [existing tests][gap-tests] cover public gaps and withheld references separately. A mixed public and sealed case is still needed.

### High — Archive, discovery and inspect are incomplete

A type query for `admission-decision` reaches the [original type map][type-query], which contains only the [13 legacy types][subjects]. The [archive reader][archive] calls the [original canonical validator][validator], which does not dispatch admission types. [CLI inspect][inspect] depends on these paths. Individual revision reads and incoming links cannot establish admission listing, a valid archive round trip, linked history, search freshness or visibility of the original intake.

The [privacy test][leaks] checks the serialized export response for secret values without first requiring export success. A failed export can satisfy that assertion. The public decision gate checks Finding IDs, but arbitrary prose and the future projection still need disclosure checks. Require successful export, restore, search and inspect with seeded restricted and sealed data, then check for leaked content, IDs and counts. No public leak is asserted from this evidence.

### Medium — Private inspection cost and evidence availability

[Private inspection][private] pages through all revisions under the writer lock. The impact on concurrent decisions at scale is unmeasured. The worker also reports that an imported archive has no local seals. Evidence unavailable to the checking store must remain unknown. Absence of those seals cannot establish complete inspection. See `b07-private-gate`.

## Contract 3 §41 coverage

The [20 required cases][cases] are listed in specification order. References such as `records:573` mean line 573 of `test/admission-records.test.mjs` in the [pinned tests][tests]. The evidence column describes the closest available check. No integrated §41 suite or final-commit run was supplied.

| # | Scenario | Component evidence and remaining demonstration |
| --- | --- | --- |
| 1 | New upload | `intake:69` reads a disposition. Show that submission creates no Core record. |
| 2 | Core admission | `records:389`, `gates:167` check the consequence and exact scope. Commit it atomically without another approval. |
| 3 | Registry inclusion | `records:514`, `gates:317` reject file claims. Verify the published historical view. |
| 4 | Dual representation | `records:495`, `store:172` exercise two linked classes. Verify separate scopes in discovery and inspect. |
| 5 | Public model outside Core | No admission scenario demonstrates that public availability alone leaves it outside Core. |
| 6 | Publisher disappears | No scenario demonstrates recorded loss risk without automatic rights or admission. |
| 7 | High popularity, uncertain significance | `records:582` rejects a portfolio score. Popularity alone still needs a no-admission case. |
| 8 | Significant model, files unavailable | `gates:317` accepts a file-free Registry fixture. Verify the historical decision without intake. |
| 9 | Partial package | `gates:210–266` checks omitted, missing and invented entries and clause types. Verify persisted inclusions and exclusions. |
| 10 | Unknown rights | `records:526`, `gates:167` reject a bare link or unknown download access for Core. Verify the current determination at commit. |
| 11 | Conflicting authenticity evidence | `records:573` requires both sides and uncertainty. Verify the evidence survives the decision and readback. |
| 12 | Integrity mismatch | `records:487` supports citations. No workflow test preserves the original fingerprint alongside a mismatch. |
| 13 | Storage receipt alone | The suite lacks a case showing that a receipt alone cannot establish admission or retrievability. |
| 14 | Policy revision | `records:593`, `store:224` preserve revisions. Verify the old decision's policy pin through a new review. |
| 15 | New evidence after decline | `gates:345` checks the prior decline pin. Demonstrate a new linked review and decision. |
| 16 | Curator conflict | `records:553`, `authz:132` check recusal and grants separately. Exercise unauthorized and authorized replacement in context. |
| 17 | Stale index | No admission projection compares stale results with canonical history. |
| 18 | Later legal or privacy restriction | `records:526,614` covers determinations and reassessment shape. Demonstrate changed current access with unchanged history. |
| 19 | Operator deletion request | `records:608` rejects revision of immutable types. No case demonstrates retained history and independent-copy limits. |
| 20 | Decision timeout | No decision receipt lookup and retry after an uncertain commit. The baseline's database timeout cases concern earlier operations. |

Further component coverage includes two-collection isolation, designation and grant expiry (`authz:45–266`), multipart corruption and later releases (`intake:105–193`), withdrawal and supersession (`gates:338–357`), generic-write refusal, forged import and rollback (`store:181–212`), and private evidence failure and disclosure checks (`private:193–262`). Missing service tests include stale moves, mismatched replay, competing decisions across sessions and failure between individual public and private writes.

## Test evidence

These are worker-reported local results. I verified the source snapshots and result digests for this report. I did not rerun the product suites. Runs overlap and used different stages of the source, so adding their totals would double-count tests.

### Unmodified Tessera base only

| Result | Command and target | Total | Pass | Fail | Skip | Outcome |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| `b02-offline` | `npm run check` | 1,969 | 1,968 | 1 | 0 | Exit 1. Offline install, typecheck and build passed. The same test failed on repeat. |
| `b03-pg16` | `npm run test:postgres` · PostgreSQL 16.16 | 148 | 148 | 0 | 0 | Exit 0, live server |
| `b03-pg17` | PostgreSQL 17.7 setup | — | — | — | — | Unrun. Shared memory initialization failed at `shmget`. |
| `b06-pg17` | `npm run test:postgres` · PostgreSQL 17.12 | 148 | 148 | 0 | 0 | Exit 0, live server over TCP after a socket startup failure |
| `b03-pg18` | `npm run test:postgres` · PostgreSQL 18.7 | 148 | 148 | 0 | 0 | Exit 0, 93 live and 55 other checks |

The [PostgreSQL runner][pg] lists eight existing files, mixing live, memory and embedded checks. It has no Job 6 suite. The 17.12 run supplies the missing major-version baseline after the failed 17.7 attempt. The goal's source checks flagged `b02-offline` and `b03-pg17` without a stated reason. Their execution details are attributed to those workers.

The recurring failure at `test/pg-client-socket.test.mjs:78` was `listen EPERM` during Unix socket setup before the client ran. The base result also records that `test/intake-input.test.mjs:191–195` returned early on that error, leaving its socket-file assertion unexercised despite zero reported skips. A TCP control passed. The original socket case still needs a successful run.

### Implementation stages

| Result | Local check | Observed result and limits |
| --- | --- | --- |
| `b01-records` | `npm run check -- test/admission-records.test.mjs` | 27/27. Full run 1,994/1,996, zero skipped. Its base control passed 1,967/1,969. Both saw the socket error and a killed lease suite. The lease suite passed on a smaller rerun. |
| `b01-authority` | Selected `npm run check` groups and direct Node tests | 395/395 and 223/223. Separate shards passed 1,501/1,505 with one socket failure and three guard-dependent skips that passed under the guarded command. Isolated intake operations and leases passed 40/40 and 45/45 after resource-related interruptions. |
| `b01-intake` | Selected check and Node suites | 9/9 new reader tests, 78/78 related checks and 35/35 record/reference tests. Zero failures or skips. |
| `b01-private-findings` | Initial private and publication checks | 2/2 and 7/7. Combined private/intake/release run passed 64/66, zero skipped. The added second intake migration broke two legacy checks. |
| `b05-gates` | `npm run check -- test/admission-*.test.mjs` | 69/69, including 15 gate tests. An earlier test expected a public gap to be private. The new assertion was corrected and rerun. |
| `b07-support` | Release validator fixtures and pre-store `npm run check` | 58/58 fixture outcomes as expected. Full check passed 2,033/2,038 with five failures, zero skips, exit 1. Four counts relate to migration expectations including a parent test, one to the socket. |
| `b07-store` | `npm run check -- test/admission-store.test.mjs test/persistence-*.test.mjs` and five other admission suites via `node --test` | 323/323 and 69/69 after fixture and installation retries, zero skips. Memory and PGlite. |
| `b07-private-gate` | Full `npm run check` on the assembled work including the private change | **2,051 passed of 2,052, one failure, zero skipped, exit 1.** Only the socket failure remained. The worker reported five failures in 2,040 tests before its edits. A parallel attempt lost two files that passed in the full run. |

The migration regression in `test/intake-adapters.test.mjs:112` and `test/intake-private.test.mjs:481,522` was addressed in code. The private classifier also changed from a security-name prefix to counting every sealed observation except coverage summaries as security evidence. Earlier foundation checks used several Node versions. The latest two component reports used Node 24.21.0. The last full result identifies the worker's assembled source by stage, with no frozen SHA or tree in its report.

## Release inventory

| Required item | Status at the pinned trunk |
| --- | --- |
| One product commit directly on `041155b` with no attribution trailers | Absent. No candidate or final freeze, product commit ID, release tree, parent check or trailer check. |
| `delivery/tessera-job-6.bundle` | Absent. No release size, SHA-256 or reconstruction result. |
| `delivery/tessera-job-6.patch` | Absent. No release size, SHA-256 or independent patch application result. |
| `delivery/SHA256SUMS` and freeze metadata | Absent. No `delivery/FROZEN.json`. The example files and temporary fixture reconstructions in `b07-support` supply no release hashes. |
| Final offline, PostgreSQL 16, 17 and 18 runs | All four unrun. No counts exist for a frozen product. |
| Independent review and release report | Both review targets and the downstream report target were waiting. This document reports the partial handoff. |

Release requires a working decision and access service, corrected private coverage accounting, archive and discovery integration, and the missing conformance and failure tests. After integration, freeze one product commit on the verified base. Generate the bundle, binary-capable patch and checksums from that commit. Fetch the bundle over the base and apply the patch independently to confirm the same tree. Run the offline and live admission suites and obtain a severity-ranked review with explicit non-authorship against that exact commit. Any subsequent product edit requires new release evidence.

[base]: https://github.com/khaed1/Tessera/commit/041155b02966ef9fd45548c729a893211d680340
[base-tree]: https://api.github.com/repos/khaed1/Tessera/git/trees/35bcdf9966b84b0db7e899870f8592387299f377
[base-files]: https://codeload.github.com/khaed1/Tessera/tar.gz/041155b02966ef9fd45548c729a893211d680340
[trunk]: https://github.com/identity-md-launches/goal-3943-tessera-job-6/tree/3a046f3e94b17fdabca11180d2457cbc52837a8b
[overlay-files]: https://codeload.github.com/identity-md-launches/goal-3943-tessera-job-6/tar.gz/3a046f3e94b17fdabca11180d2457cbc52837a8b
[private-diff]: https://github.com/identity-md-launches/goal-3943-tessera-job-6/commit/3a046f3e94b17fdabca11180d2457cbc52837a8b
[tools]: https://github.com/identity-md-launches/goal-3943-tessera-job-6/tree/3a046f3e94b17fdabca11180d2457cbc52837a8b/delivery/tools
[tests]: https://github.com/identity-md-launches/goal-3943-tessera-job-6/tree/3a046f3e94b17fdabca11180d2457cbc52837a8b/test
[contract]: https://github.com/khaed1/Tessera/blob/041155b02966ef9fd45548c729a893211d680340/docs/architecture/canonical-data-contracts-and-domain-interface-specifications.md#L1020-L1565
[cases]: https://github.com/khaed1/Tessera/blob/041155b02966ef9fd45548c729a893211d680340/docs/architecture/canonical-data-contracts-and-domain-interface-specifications.md#L1502-L1527
[authz]: https://github.com/identity-md-launches/goal-3943-tessera-job-6/blob/3a046f3e94b17fdabca11180d2457cbc52837a8b/src/persistence/authz.ts#L80-L230
[types]: https://github.com/identity-md-launches/goal-3943-tessera-job-6/blob/3a046f3e94b17fdabca11180d2457cbc52837a8b/src/contracts/canonical/admission/types.ts#L436-L440
[rules]: https://github.com/identity-md-launches/goal-3943-tessera-job-6/blob/3a046f3e94b17fdabca11180d2457cbc52837a8b/src/contracts/canonical/admission/rules.ts#L102-L204
[intake]: https://github.com/identity-md-launches/goal-3943-tessera-job-6/blob/3a046f3e94b17fdabca11180d2457cbc52837a8b/src/admission/intake.ts#L218-L288
[discovery]: https://github.com/khaed1/Tessera/blob/041155b02966ef9fd45548c729a893211d680340/src/persistence/discovery.ts#L165-L175
[access]: https://github.com/identity-md-launches/goal-3943-tessera-job-6/blob/3a046f3e94b17fdabca11180d2457cbc52837a8b/src/contracts/canonical/admission/types.ts#L352-L376
[core-gate]: https://github.com/identity-md-launches/goal-3943-tessera-job-6/blob/3a046f3e94b17fdabca11180d2457cbc52837a8b/src/admission/gates.ts#L165-L183
[store]: https://github.com/identity-md-launches/goal-3943-tessera-job-6/blob/3a046f3e94b17fdabca11180d2457cbc52837a8b/src/persistence/admission-store.ts#L16-L186
[private]: https://github.com/identity-md-launches/goal-3943-tessera-job-6/blob/3a046f3e94b17fdabca11180d2457cbc52837a8b/src/persistence/admission-private.ts#L72-L145
[migrations]: https://github.com/identity-md-launches/goal-3943-tessera-job-6/blob/3a046f3e94b17fdabca11180d2457cbc52837a8b/src/persistence/postgres/migrations.ts#L213-L259
[outcomes]: https://github.com/identity-md-launches/goal-3943-tessera-job-6/blob/3a046f3e94b17fdabca11180d2457cbc52837a8b/src/contracts/canonical/admission/types.ts#L169-L226
[gate-tests]: https://github.com/identity-md-launches/goal-3943-tessera-job-6/blob/3a046f3e94b17fdabca11180d2457cbc52837a8b/test/admission-gates.test.mjs#L166-L357
[links]: https://github.com/identity-md-launches/goal-3943-tessera-job-6/blob/3a046f3e94b17fdabca11180d2457cbc52837a8b/src/persistence/admission-store.ts#L68-L141
[append]: https://github.com/identity-md-launches/goal-3943-tessera-job-6/blob/3a046f3e94b17fdabca11180d2457cbc52837a8b/src/persistence/admission-store.ts#L143-L186
[race]: https://github.com/identity-md-launches/goal-3943-tessera-job-6/blob/3a046f3e94b17fdabca11180d2457cbc52837a8b/test/admission-store.test.mjs#L224-L231
[receipt]: https://github.com/identity-md-launches/goal-3943-tessera-job-6/blob/3a046f3e94b17fdabca11180d2457cbc52837a8b/test/admission-private.test.mjs#L92-L110
[coverage]: https://github.com/identity-md-launches/goal-3943-tessera-job-6/blob/3a046f3e94b17fdabca11180d2457cbc52837a8b/src/admission/gates.ts#L66-L107
[gap-tests]: https://github.com/identity-md-launches/goal-3943-tessera-job-6/blob/3a046f3e94b17fdabca11180d2457cbc52837a8b/test/admission-gates.test.mjs#L267-L315
[type-query]: https://github.com/khaed1/Tessera/blob/041155b02966ef9fd45548c729a893211d680340/src/persistence/discovery.ts#L56-L77
[subjects]: https://github.com/identity-md-launches/goal-3943-tessera-job-6/blob/3a046f3e94b17fdabca11180d2457cbc52837a8b/src/persistence/contracts.ts#L53-L67
[archive]: https://github.com/khaed1/Tessera/blob/041155b02966ef9fd45548c729a893211d680340/src/persistence/export.ts#L90-L111
[validator]: https://github.com/khaed1/Tessera/blob/041155b02966ef9fd45548c729a893211d680340/src/contracts/canonical/records.ts#L338-L351
[inspect]: https://github.com/khaed1/Tessera/blob/041155b02966ef9fd45548c729a893211d680340/src/cli/inspect.ts#L91-L108
[leaks]: https://github.com/identity-md-launches/goal-3943-tessera-job-6/blob/3a046f3e94b17fdabca11180d2457cbc52837a8b/test/admission-private.test.mjs#L236-L262
[pg]: https://github.com/khaed1/Tessera/blob/041155b02966ef9fd45548c729a893211d680340/scripts/test-postgres.mjs#L7-L10
