# Tessera Job 6.4 - admission re-review

**Verdict: HOLD.** Two Medium defects are unresolved on the candidate. No High was established.

| ID | Severity | Statement |
|---|---|---|
| **RL-3-R-W** | Medium, open | After a candidate revision widens reach, an earlier peer disclosure is re-read as the replacement designation for a second, still-pending original recusal. An actor whom nobody designated for that recusal then commits a Core admission, live and after restore. Residual of RL-3-R; decides choice 3a. |
| **CLK-1** | Medium, open | `submit` picks the direct-curator route from a clock read taken before the serialized write, and the write re-checks only the submit grant. Across the expiry of the caller's decide grant the call publishes directly and its reply depends on a sealed-text comparison; a steady call at the same instant is held with a uniform reply. F6 is partly fixed. |

Ten Low findings (CLK-2, POL-COST, BAS-1, BAS-2, PV-1, LG-1, DER-D, Flow-Review, AR-1, AP-1) and the Info notes in section 9 do not hold the release. Of the Job 6.3 findings, POL-1, COLL-1, RMA, RP-1 to RP-6, CF-1 and the export Info note are fixed as filed; RL-3-R is partly fixed (R1, R2, R3 fixed, RL-3-R-W open). The Job 6.2 fixes hold. Choices 3b to 3e are acceptable bounded limits; 3a is a real defect once relations change. HOLD stands on RL-3-R-W alone; see the severity note under CLK-1.

## 1. What this report rests on

- **The goal.** Review only. It built no code: `trunk` is null in the goal record, so there is no repository or wave commit to name, and no Tessera source was changed.
- **Item results.** 19 batches, 50 items, all accepted, none failed, merged into two root results: root-1-01 (SHA-256 `17c4309be2e588b15b230274f67eff12c14c64bebbed4e8e0907c692c46978d0`) and root-1-02 (`a5b737955f87b3dbdfacb72c4670143f0c601fa6946ba8088a1164d1770595ae`). Each root lists its 25 inputs with full SHA-256. Results are cited as `bNN/key`, where b01 release-proof, b02 review-maps, b03 choice-tests, b04 choice-evidence, b05 replay-cases, b06 admission-rules, b07 operation-tests, b08 contract-coverage, b09 admission-checks, b10 intake-review, b11 collision-verification, b12 policy-work, b13 record-rulings, b14 contract-followup, b15 legacy-recusal, b16 policy-pins, b17 replay-comparison, b18 withdrawal-history, b19 reassessment-controls.
- **Reruns while writing, marked [W].** I fetched the 50 item results by SHA-256 (all matched), repeated the release check, built the candidate in a scratch directory (`npm run install:offline`, `npm run build`, both exit 0), and reran every attached probe, the Job 6.3 probes that need only the candidate, and the shipped admission tests. Output marked [W] is from those runs. Where an item result reports the same probe, the output agreed (apart from one random intake ID printed by `scope-exact.mjs`).
- **Limits that apply throughout.** Local synthetic fixtures on the memory store and PGlite only. No native PostgreSQL, hosted CI, production timing or crash-recovery claim. [W] ran on Node 24.22.3 / npm 11.19.1; the package pins 24.21.0 / 11.19.0 (npm warned, nothing failed), and most item runs used 24.21.0. A check that was not run is reported as not run, never as a pass.
- **Contract 3** is `docs/architecture/canonical-data-contracts-and-domain-interface-specifications.md` §28-43 (lines 1022-1565). It is identical in base and candidate ([W]: empty diff, file SHA-256 `2a2d0e4cdf32ca7223864fe4875dc874482997a4e69766539b8194179ec176f7`). b02/contract and b02/history read it in full and index its obligations and the earlier rulings (HANDOFF.md Job 6 and 6.1 rows, `imd/verification/`); they ran no tests. The completed reviews state they read §28-43 in full; b07/lifecycle and b05/intake did not complete one.

Path aliases: **A** `src/admission/`, **P** `src/persistence/`, **R** `src/contracts/canonical/admission/`, **S** `schemas/admission/admission-record.v1.schema.json`, **D** `docs/persistence/README.md`, **H** `test/support/admission/`. J62 and J63 are `imd/verification/job6-2/` and `job6-3/` in khaed1/claude at the revision below. Every file:line is on the candidate, which exists only in the bundle and patch.

## 2. Release identity (checked first)

| Check | Result |
|---|---|
| Evidence repository | khaed1/claude, branch claude/kind-shannon-ipnors, commit `cc6d1ab8d6f2363b91a38f657d55e8596b9c4c93` (branch resolved by b01/round6; [W] fetched that commit) |
| `sha256sum -c SHA256SUMS` in `imd/verification/job6-1/round6/release/` | bundle OK, patch OK |
| `tessera-job-6.1-r6.bundle` | 382548 bytes, `ffa8ae7903a58623ec44a9cffc9f4bd5dcc7343665303f813deda7cecabd2fcd` |
| `tessera-job-6.1-r6.patch` | 1467964 bytes, `f80355dc165c7e1f5c3b8c3c57b02ec2901129b0969563e1f79bcdedd99c1439` |
| `SHA256SUMS` | 183 bytes, `e79eb2aedd9516d2692131074cb40777d1509708429cb2e960cf5424835f16db` (measured; nothing outside the folder pins the manifest itself) |
| `git bundle verify` | exit 0; requires `041155b02966ef9fd45548c729a893211d680340`; one ref, `refs/heads/job61-r6-release` |
| Fetch of that ref | commit `f5574c7795c591e91ea7c056d277b71c5127e7d8`, sole parent `041155b0...`, tree `861a9e30d71af9288dcd5063763c2949ae0beebc` |
| Patch on 041155b | in a separate repository holding only the base (candidate object absent): `git apply --cached` exit 0 with one "new blank line at EOF" warning; `git write-tree` = `861a9e30...` |
| Size of change | 121 files, +24160 / -136 |

Sources: b01/round6 (`verified=true`); repeated by b08/baseline, b09/clock, b14/surface, b18/lifecycle, b19/scope; and [W]. All agree.

## 3. Job 6.3 findings

"Fixed" means the behaviour as filed. A related new failure is listed separately in section 8.

| Finding | Status | Evidence |
|---|---|---|
| **POL-1** (Medium) | **Fixed** | A/policy-schedule.ts:28-63, A/current.ts:602-615, P/admission-archive.ts:208-221. For each of the four unsupported legacy spellings, on real round-4 stores: an earlier valid policy with a later start takes effect at its time; a fallback already started at the bad row's commit time stays blocked; equality and unknown commit time covered; other collections unaffected (b03/policy; b04/policy D and R controls; b08/baseline r8-policy-held). The old J63 script logs invalid Registry decisions even on clean controls because of RMA, so the adapted decline and assessed-Registry controls are the evidence. |
| **RL-3-R** (Medium) | **Partly fixed** | R1-R3 are fixed on stable relations; RL-3-R-W is open. |
| RL-3-R R1, wrong replacement | Fixed | A disclosure on G no longer fills X2's own pending replacement: B is denied live, after restore and as Core steward (b03/recusal, b06/reach). J63 `rl3/rl3.mjs`, unchanged: `91 as wanted, 0 not` on memory and on PGlite (b04/recusal, b08/baseline, [W]). |
| RL-3-R R2, unrelated freeze | Fixed | X1's pending state no longer blocks T, which only X2 reaches; C succeeds live and restored (b03/recusal, b06/reach, r8-recusal in b08/baseline). |
| RL-3-R R3, lost designation | Fixed | An entry on G that T cannot see does not displace C on T (b04/recusal, b06/reach). J63 `replacement/check.mjs` exits 1 at its obsolete two-entry list assertion (b04/recusal, [W]); the one-line adaptation is stable (b04/recusal). |
| **COLL-1** (Low) | **Fixed for new writes** | P/admission-held.ts:436-454,514-559,595-730. The second actor's whole request is kept under its own curator-facing heldRef. Both publication orders, exact withdrawal, rejection, retries and reply equality for occupied against free references (b03/collision, b07/held, b11/collision M/E/D). J63 `collision.mjs` exits 1 because it asserts the old loss ([W]). Entries stored by older builds as digest only stay unrecoverable. |
| **RMA** (Low) | **Fixed** | R/rules.ts:369-384, P/admission-decisions.ts:59-69,110, P/admission-archive.ts:53-60,80. Bare, opaque, prose-only and empty-review Registry bases are refused with no append; direct, dissenting, review-backed and own-completeness bases are accepted (b04/registry, b06/basis, b09/basis 8/8). J63 `records/check.mjs` exits 1 at its bare Registry decision, which is the intended refusal ([W]). |
| **RP-1** / PL-1 | Fixed | P/admission-curation.ts:103-112, P/admission-archive.ts:222-230. Revision by another submitter denied live; replay checks the predecessor's attribution; the owner control imports 3 revisions, 2 subjects, 3 operations, 3 events and a bad archive leaves the destination empty (b09/subject, b05/embedded). |
| **RP-2** / RMB | Fixed | R/rules.ts:318-342, P/admission-archive.ts:48-52,309-329. Missing or non-criterion advice key, unoffered class, old assessment in a current review, old review in a decision and wrong policy revision are refused live and on a re-hashed import (b05/advice R1-R4). J63 `curation-parity.mjs` exits 0 but prints `live-only rules: 1`: its source regex misses the shared `cited.policy` check, and the runtime negatives pass ([W], b05/advice). |
| **RP-3** / PL-2 | Fixed for the public rule; sealed part is live-only (3e) | A/gates.ts:77-145, P/export.ts:259-294. Restore re-reads the pinned public intake at its ledger position for every outcome and refuses omitted or foreign observations atomically (b04/sealed, b05/embedded; b10/intake M: 50 cases per store, 20 imports succeed, 30 refused). |
| **RP-4** / PL-3 | Fixed | P/admission-store.ts:124-141, P/admission-archive.ts:187-191. Finding and revision tokens inside records and operationRef are recognised case-insensitively; unknown ones are refused live and on full re-hashed import (b05/embedded M1-32, b09/subject). b03/sealed's contrary hint used a helper only and is superseded by those full imports. |
| **RP-5** | Fixed | R/rules.ts:347-352, P/admission-curation.ts:74, P/admission-archive.ts:234-235. A bare URL or "public" label cannot establish an allowance, live or on import (b05/allowance). |
| **RP-6** | Fixed | P/admission-archive.ts:246-266, A/current.ts:506-525. Replay checks the governing trigger at filing time, the overlap, exclusion of the request's own allowance and the exact head, for narrow and wide scopes and both encodings (b05/trigger, b08/flow). |
| **CF-1** | Fixed | H/history.mjs:345-472 adds the admitting authenticity case, the Core integrity case, the older restored copy and the deletion case (§41 rows 11, 12, 17, 19); seven added tests per store run in the shipped suite (b08/conformance). J63 `scope-check.mjs` still prints the old examples (`CF-1 source: 11 deferred; 12 declined; ...`, [W]) because it matches old source shapes; it proves nothing either way. |
| **Export Info** | Fixed | D:438-453 states the conditional whole-store export failure. A decision that used the schedule exports; one that used the blocked fallback keeps export refused even after repair; unsupported dates still refuse import (b03/policy, b04/policy X). |

**Probes rerun [W], unchanged J63 sources against the candidate:** `rl3` 91/0 on each store; `rr1/boundary` `45 labeled cases passed` on each; `receipts/receipt-boundaries` `32 case groups passed` on each; `cc5-reconstructed` `restore=exact` on each. Exit 1 for a stated, non-product reason: `hr1` and `public-links-runtime` (their fixtures cite a Registry assessment they never store; the adapted runs complete in b07/privacy, b05/embedded, b09/subject), `collision`, `records/check`, `replacement/check` (above), `public-links-source` (pins an old HEAD). `basis.mjs` and `legacy/` need a round-4 build: run by b04/registry, b06/basis and b15/reach, not by me.

**Shipped tests [W]:** `node --test --test-concurrency=4 test/admission*.test.mjs` gives tests 853, pass 853, fail 0, skipped 0 over 44 files, the same count as b08/baseline. J63 `suite.sh`'s seven files are a subset (242/242 in b08/baseline). These pass with both Medium defects present, so they do not cover them.

## 4. Job 6.2 fixes still hold

| ID | Status | Evidence, qualification |
|---|---|---|
| CC-1 (High) | Holds | New unsupported date spellings leave the ledger unchanged; bad legacy rows affect only their own collection (b03/policy, b04/policy, b12/policy). |
| CC-2a, CC-2b | Holds | Contradictory model, version or release refused live and on import; a held identity cannot hide a recusal. P/admission-store.ts:84-122, P/admission-held.ts:276-303 (b09/subject, b06/reach). |
| CC-3 | Holds | A sole unknown, not-met or not-applicable result, or an absent class, cannot support a positive (b05/advice). Weighing mixed criteria stays curator judgement. |
| CC-4 | Holds | Opaque Core, partial, both and supersession bases refused; direct, review-backed and own-completeness accepted (b04/registry; b06/basis M, 11 negatives for each of 4 shapes per store). |
| CC-5 (and "CC-12") | Dismissal upheld | The same label keeps distinct exact pins through import (b16/policy; [W] `restore=exact`). The probe is a reconstruction. The record defines no separate CC-12 beyond "CC-5/12 dismissed"; none is invented here. |
| CC-6 | Holds | Opposite outcome under `reaffirms` refused live and on replay, R/rules.ts:309-315 (b19/scope 2/2). AP-1 is a different, same-outcome case. |
| CC-7, CC-9 | Holds | P/admission-curation.ts:88-112,155-175 (b05/trigger, b09/subject). |
| CC-8 | Not assessed | Owner-deferred; excluded. |
| CC-10 | Holds | A/views.ts:336-405; scope, file status and separate Core and Registry dimensions (b14/projection, b05/allowance). |
| CC-11, AV-1 = RD-1 | Holds | Freshness comes from the source ledger, A/views.ts:189-201, src/cli/inspect.ts:158-223 (b14/projection, b14/surface). |
| EF-4 | Holds | Raw-row warning at D:493-496, docs/intake.md:292-298, P/contracts.ts:578-589 (b14/surface). |
| RC-1, RC-2 | Holds | P/admission-store.ts:84-93,110-120 (b09/subject). |
| RL-3 | Holds | One direct hop, original self-recusal only; rl3 91/0. |
| RR-1 / EF-2 | Holds | +1 ns and year 2099 refused with zero restored rows; equal and earlier accepted (b06/clock, b09/clock, [W] rr1). |
| RR-2 | Holds | Actor, capability and receipt binding, P/admission-archive.ts:194-203 (b06/clock). |
| RO-1 | Holds | Dependent held work is hidden from, and cannot be handled by, a recused curator in both arrival orders, including paging beside collision heldRefs (b07/held, b11/collision). |
| HO-1 | Holds with steady grants | Replies equal for free and occupied references (b11/collision, 16 comparisons each way). CLK-1 is a separate boundary. |
| HO-2, HO-3, HO-4 | Holds | P/admission-held.ts:342-356,392-395,425-454. 19,999 and 20,000 bytes publish, 20,001 is refused before receipt; equal work counts, no constant-time claim (b03/collision, b11/collision). |
| CAL-1 | Holds | Full fractional precision, inclusive start (b06/clock, b09/clock). |
| HR-1, HR-2 | Hold as filed | Reconstructions; adapted control 15/15 per store (b07/privacy), 22/22 focused (b13/privacy), [W] receipts. PV-1 and PV-2 are other paths. |
| EF-1/COST-1, COST-2, EF-3, FC-39.1 | Rulings unchanged | Linear cost accepted (POL-COST is a new term); COST-2 was not a finding; EF-3 overlap ruling holds (b05/trigger); FC-39.1 stays a curator duty (b08/conformance). |

## 5. Job 6 and 6.1 rows

| IDs | Disposition |
|---|---|
| Job 6-a | Atomic commit holds: a dual decision adds 3 revisions, 1 receipt, 3 events; 11 SQL-cut rollbacks leave nothing partial (b07/ledger). No crash campaign. |
| Job 6-b, 6-c, 6-d | Hold (b05/trigger; b04/sealed; b14/surface). |
| D1, F1, F8 | Hold: recusal applies when the review is omitted; mutual and peer recusal; no self-designation (b06/authority). |
| D2, D3, D4 | Hold as filed for prose (b07/privacy, b13/privacy). PV-1 is outside prose. |
| D5, D8, D9, F13a | Hold (b14/surface: M 37/37, F 8/8; 14 authorized methods, no grant-free append). |
| D6 | Holds: a restored Core retry returns `incomplete`, non-Core replays (b04/sealed, b07/ledger, [W] parity lines). |
| D7, F2, F4, F5 | Hold (b05/trigger; b04/sealed; b07/derived, b14/projection). |
| F3, R3-3 | Hold: withdrawal after a final decision refused; own withdrawal before a decision is intended; 10/10 (b18/lifecycle, whose `f3.mjs` was not in the handed result). |
| F6 | **Partly fixed**: ordinary held replies are uniform; CLK-1 is open. |
| F7, N1, R3-1, R3-2 | Hold: subject, intake and >=50% content relations, one hop (b06/reach). |
| F10 | Holds (b06/clock). |
| N2, N3, N5 | Hold: exact own-copy withdrawal; `publishHeld` re-checks both grants at write time; no reservation of a public reference (b11/collision, b09/clock). |
| R3-4 | Accepted boundary, unchanged. |
| F9/N4, F11/F12, F13/N7, N6, RL-1/RL-2, held state lost on restore, unsupported date forms | Accepted limits, not counted. Three findings are counted because they exceed a documented limit: RL-3-R-W (RL-1/2 accept wider *exclusion*, not new authority), POL-COST (F9/N4 accept *linear* cost), PV-1 (F11/F12 accept excerpts and paraphrase, not a whole value). CLK-1 is outside N6: no human publication step is involved. |

## 6. Did the fixes break anything

| Property | Result |
|---|---|
| Recusal: one direct hop, original source only | Holds on stable relations; peers do not become sources (rl3 91/0). Broken for replacement authority after a revision: RL-3-R-W. |
| Sealed data | Sealed Finding text, pins and counts stay out of public rows, replies, search, views and exports in the D2-D4, HR and F2 matrices (b07/privacy, b13/privacy, b04/sealed). Two gaps: PV-1 (Low) and the reply distinction in CLK-1. |
| Uniform held replies | Hold with steady grants, including COLL-1's occupied references (b11/collision). Not across a decide-grant expiry: CLK-1. |
| Core authority | A Core grant alone does not appoint a non-steward, and a host change alone does not fill a pending replacement (`C-under-B=denied`, [W] case D7). Grants bind time, action and collection; pins bind candidate, policy and outcome (b06/authority). Exception: RL-3-R-W. |
| Times bound to the operation clock | Canonical writes bind policy choice, attribution, act bounds, receipts and events to the serialized writer timestamp and re-check expiry and activation there; +1 ns is refused (b06/clock, b09/clock). Exceptions: route choice in `submit` (CLK-1) and `rejectHeld` (CLK-2). |
| Restore applies the live rules | Holds for RP-1 to RP-6, RMA, CC-4, time bounds and recusal: replay refuses what live refuses, including legacy round-4 U2 and round-5 Rbad (b15/reach). Gaps, each Low and each needing a history the live writer would not produce: BAS-2, LG-1, DER-D. Restore reproduces RL-3-R-W identically, so parity holds there on the wrong rule. |

## 7. The five choices

**3a - real defect as implemented; acceptable only on fixed relations.** Resolving each original recusal separately is right and is what fixes R1-R3. "One on the target wins, else the latest" is acceptable: every possible winner was designated by an eligible actor, so the rule only orders legitimate appointments (b04/recusal; observation F: a revision can change which of two legitimate designations wins, with no new authority). The no-match fallback is acceptable for the originals an entry could reach when it was recorded. The defect is that "serves" and "reaches" are evaluated against the relations as they are now (A/current.ts:341-349), so a later revision enlarges what an old entry appoints. RL-1 and RL-2 accepted that revisions widen exclusion; this widens authority. See RL-3-R-W.

**3b - acceptable bounded limit.** The rule fails closed: a policy started by the bad row's commit time is blocked, one starting later takes effect, an unknown commit time blocks all earlier ones, and a later valid publication restores the collection (b04/policy, b12/policy). Keeping export refused for a store whose legacy decision used the blocked fallback is the honest consequence, since that decision cannot be authorized after the fact, and D:438-453 documents it. Cost to accept knowingly: such a store cannot be exported by this release even after repair. POL-COST is separate.

**3c - acceptable bounded limit.** No queue order is promised. Both requests stay visible to eligible curators under distinct heldRefs, replies stay uniform, either may be published first, and the other stays held and needs a fresh reference; its own withdrawal and rejection work (b11/collision, b07/held). Not covered: older digest-only entries.

**3d - acceptable bounded compatibility limit.** Registry holds no files but §30.5 still requires a documented assessment. Old bare rows stay readable and current; export and restore refuse them, also after a valid linked correction (b04/registry H: `bare corrects succeeded ... export archive-invalid`, `bare memory restore archive-invalid revisions 0`, assessed control transfers; b06/basis). No migration is offered. D:230-238,461-477 documents the rule but gives no backup guidance for such a store (Info D-1).

**3e - acceptable bounded limit.** Leaving sealed Findings out of archives is what keeps them sealed. Restored private clearance is treated as unknown, not as cleared: restored Core retries return `incomplete` and new Core writes cannot infer clearance (b04/sealed C1/C2/V/H, b10/intake). Public obligations are replayed at each operation's ledger position. Consequence to accept knowingly: the sealed half of RP-3 has no replay check, so a re-hashed foreign archive is checked on its public half only, which F13/N7 already covers.

## 8. New findings

Each probe is attached (section 11). Unless stated, memory and PGlite print the same lines; output is [W].

### RL-3-R-W - Medium, open

**Contract:** §33.2-33.3, 36, 40. **Code:** A/current.ts:341-349 (`serves` tests `reaches` on current relations), 352-371 (`state`), 438-441 (a repeat of the current state is accepted as a disclosure), 469-482 (`storedAssignmentsAllow`); live call P/admission-operations.ts:152-185; replay P/admission-archive.ts:287-296,320-323.

A recuses with a pending replacement on two independent originals, X1 and X2. B validly designates C for X1. G is reached only by X1, T only by X2. C repeats "A -> C" on G; it is accepted because it changes nothing there. C is still denied on T. G's submitter then revises G so that X2 reaches it too, and a curator publishes the revision (C in the probe; C is not recused on G). The index now treats C's old entry as serving X2: X2 and T show C as replacement, and C commits a Core admission of T and a decline of X2. Nobody designated C for X2. If C writes the identical entry after the revision it is denied (control D0), and with distinct matching conflict texts the gap stays closed (D2). Shared text (D1), text matching no original (D3), the other original's text (D4), a Core steward with host change (D7), restore before the decision (D8) and an intake-pin change instead of a description change (I) all fail the same way. Grants and Core host checks still apply. b03/recusal and b06/reach report it on round 5 too, so it is persistent, not introduced by round 6; b06/reach V1-V7 reaches the same result with its own generator (14 of 59 comparisons differ per store, one cause).

`node recusal-small.mjs` (index only): `T designated C core true`, then the assertion `true !== false`, exit 1.
`node recusal-live.mjs memory` and `pglite` (public operations), exit 1 each; fields are X1/X2/G/T as conflict:replacement; D1 is printed in full, the other lines are shortened with `...`:

```text
PASS D0 pre=same:C/same:pending/same:C/same:pending preCore=denied held=unchanged post=same:C/same:pending/same:C+same:pending/same:pending late-G,T,Core=denied B-fills=... T=ok ...
FAIL D1 pre=same:C/same:pending/same:C/same:pending preCore=denied held=unchanged post=same:C/same:C/same:C+same:C/same:C T=ok restored=same:C/same:C/same:C+same:C/same:C X2=ok ledger=T:C:core,X2:C:declined archives=1:core-admission
PASS D2 pre=one:C/two:pending/one:C/two:pending ... T=denied ... X2=denied ledger=- archives=0:-
FAIL D3 ... FAIL D4 ... FAIL D7 ... C-under-B=denied T=ok ... FAIL D8 ... predecision-restore=ok T=ok ... FAIL I ...
memory 6 failed
pglite 6 failed
```

Six failing cases are one defect. Repair direction: fix what each entry serves at its own ledger position, and keep later widening for exclusion only. The trial edits to built JS that b03 and b06 mention are diagnostics, not a reviewed repair.

### CLK-1 - Medium, open (F6 partly fixed)

**Contract:** §33.2, 35-36, 42. **Code:** P/admission-held.ts:471-479 (`authorizer.holds(admission.decide)` at `clock()`, then `inner()`); P/admission-ledger.ts:154-176 (`authorize` re-checks the presented action, here submit, at entry and again inside the transaction); sealed comparison on the direct route P/admission-curation.ts:53-66.

T = `2026-03-01T10:00:00.000Z`, E = T + 1 ms. One actor's decide grant expires at E and its submit grant starts at E. The three clock reads of one `submit` call are shown as letters. With E/E/E both texts are held with the same reply. With T/E/E the route is chosen at T, the write is authorized as submit at E, a clean candidate is committed publicly at E, and a text equal to a sealed intake detail returns `invalid-record`. Receipt and event carry the submit grant at E, so replay accepts the row. No Core decision, no plaintext, no other actor's authority.

`node clock-independent.mjs T all`, exit 0 (columns: store, case, text, reads, result, held state, revision delta, actor, operation time, receipt time):

```text
memory held-after match EEE received held 0 - - -
memory held-after clean EEE received held 0 - - -
memory crossing match TEE invalid-record - 0 - - -
memory crossing clean TEE succeeded - 1 steward 2026-03-01T10:00:00.001Z 2026-03-01T10:00:00.001Z
```

Independent of it, b06/clock's W probe prints `0 match 3 received held 0`, `0 clean 3 received held 0`, `1 match 3 invalid-record - 0`, `1 clean 3 succeeded - 1` on both stores (b06/clock, b09/clock, [W]).

**Severity note.** Both item reviews grade this Medium, and the goal's notes carry that grade. The precondition is narrow: the caller held curator authority at the first read, when a curator may see these results anyway, and the boundary is a deterministic 1 ms fixture, not a measured frequency. An owner who regrades it Low does not change the verdict. Repair direction: decide the route at the writer timestamp, or hold uniformly when decide authority is not valid there.

### CLK-2 (= AUTH-1) - Low, open

**Contract:** §33.2, 36. **Code:** P/admission-held.ts:586-592 (authority checked once at entry), 711-725 (the transaction reads later clocks without re-checking). A decide grant valid at entry can record `rejected` at E = expiresAt; `publishHeld` over the same boundary is denied. No public append; a later authorized curator cannot publish the rejected entry. Reported twice (b06/authority E, b06/clock Y), counted once.

`cd T && node --input-type=module < ../expiry.mjs`:

```text
openMemory crossing publish denied crossing reject succeeded expired reject denied valid reject succeeded
reject rejected 2026-03-01T10:00:00.001Z
retry received rejected continuing publish invalid-request
```

### POL-COST - Low, open

**Context:** §35, 39.2; beyond the accepted linear F9/N4. **Code:** A/policy-schedule.ts:36-49, called from A/current.ts:602-615. Every unsupported legacy row walks all earlier supported rows of its collection on each rebuild. `node cost.mjs` (columns: rows, mixed legacy, inner-loop executions, a policy is selected):

```text
32 false 0 true
32 true 256 false
64 false 0 true
64 true 1024 false
128 false 0 true
128 true 4096 false
```

Counts, not latency. Needs legacy rows; current writes refuse such dates. b12/policy measures the same 256/1024/4096 on real round-4 histories through both stores; no outage shown.

### BAS-1 - Low, open

**Contract:** §30.5, 30.7. **Code:** S:777-819,1137; A/gates.ts:195-208 (clause keys must exist, their kind is not required to be a criterion); replay P/admission-archive.ts:66-71. A policy whose only clause is a procedure ("Record the meeting date.") supports a current Core admission that names no selection criterion. Output of `basis-criterion.js` (run as in section 11):

```text
openMemory keys - own true invalid-record
openMemory keys minutes own false invalid-record
openMemory keys minutes own true succeeded
criteria 0 current true allowed export/import equal counts, restored minutes
```

b09/basis confirms with its own audit (P0 against S1).

### BAS-2 - Low, open

**Contract:** §29(5), 30.5, 36. **Code:** live A/gates.ts:207-209 and P/admission-decisions.ts:85-91 (Core needs the candidate's own intake pin); replay P/admission-archive.ts:64-65 (`!candidate.intake ||` accepts a candidate with no pin). A Core or both decision whose candidate has no intake pin is refused live, but the same rows placed in a store by the test-only seeding helper export and import as current and allowed. Output of `basis-pin.js` (columns after `basis`: live, export, import, current/access):

```text
openMemory core pin false basis true invalid-record succeeded succeeded true/allowed
openMemory both pin false basis true invalid-record succeeded succeeded true/allowed
openMemory registry pin false basis true invalid-record archive-invalid archive-invalid -
openMemory core pin true basis true succeeded succeeded succeeded true/allowed
```

Needs a foreign history; intake, assessment and allowance are real. A public rule that replay can check, so F13/N7 does not cover it. b10/intake B repeats it on same-store imports.

### PV-1 - Low, open

**Contract:** §32.5, 38. **Code:** P/admission-private.ts:57-68 (an identity-shaped value in an `...Id` field is treated as structural), 128-137; R/types.ts:83-86. A curator who already knows a whole sealed value shaped like an evidence URN can place it as an unresolved evidence ID: the same value as rationale is refused, as evidence ID it enters a public Core decision, the export, the restored row and the CLI. `cd T && node ../evidence.mjs memory seal` (also `gap`, `pglite`):

```text
memory seal core invalid-record succeeded succeeded 1 false,false,false,true,false,false,true,true,true
```

Flags: in the earlier export, error, reply, new row, search, Core view, new export, restored row, CLI. No unknown text is recovered. Fresh run in b07/privacy; b13/privacy re-read it without rerunning; [W].

### LG-1 and DER-D - Low, open (two findings, one probe)

**LG-1.** §30.4-30.5, 36. P/admission-operations.ts:100-110,176-186; P/admission-archive.ts:174-193,309-329. Live, advice is its own operation and a decision needs a stored review. Replay accepts one receipt carrying advice and decision together, in either order. **DER-D.** §30.5-30.6, 38. P/admission-decisions.ts:166-209; P/admission-store.ts:193-227. Live, a derived archive record inherits its decision's mixed disclosure; replay does not compare it, so a public-only derived row beside a mixed decision imports and re-exports exactly. Neither changes an outcome or releases evidence; both need a foreign history. `node parity.mjs`:

```text
M group base succeeded succeeded operation-ref-reused exact
M reverse base succeeded succeeded operation-ref-reused exact
M both core-D succeeded succeeded incomplete exact
M registry historical-registry-D succeeded succeeded replay exact
M both core-plus archive-invalid empty
```

The `-plus` (+1 ns) and `-scope` controls are refused. Sources: b07/ledger, b07/derived, b13/parity.

### Flow-Review - Low, open

**Contract:** §30.4, 35-36. **Code:** P/admission-operations.ts:194-215; S:984-1049 (a review requires a conclusion with one of six recommendations). No record can state who has taken responsibility for a review while advice is still open. `cd T && node opening.mjs`: `O invalid-record delta 0` (`/conclusion=required`), `N invalid-record delta 0` (`/conclusion/recommends=enum`), `A succeeded delta 1`. Sources: b08/flow, b14/opening.

### AR-1 - Low, open

**Contract:** §40 ("create a new review and decision linked to the prior outcome"), §41.15. **Code:** P/admission-decisions.ts:41-68,77-110; P/admission-operations.ts:100-112; R/rules.ts:369-383. After files are recovered, a decline can be replaced by a current Core admission with zero review rows. `node recovery.mjs`:

```text
openMemory reconsiders cited stale-revision invalid-record pins 1 live=restore 1/1/declined -> 1/01/core
openMemory reconsiders absent stale-revision invalid-record pins 0 live=restore 0/1/declined -> 0/01/core
```

An audit-trail gap; authority, assessment, intake and allowance are present. Sources: b14/reassessment, b19/recovery.

### AP-1 - Low, open

**Contract:** §30.5-30.6, 34, 36. **Code:** R/rules.ts:312-315 (`truthfulPriorRelation` compares the outcome only); A/gates.ts:178-184. A partial admission can drop a file under `reaffirms`. `node scope-exact.mjs`, changed arm on both stores: `"relation":"reaffirms","outcome":"partial","included":[12,11],"removed":"file-12","exclusions":[1,2],...,"roundTrip":"equal"`; the unchanged arm prints `[12,12]`. The new scope and history are correct and visible; only the relation label understates the change. D:239-241 defines `reaffirms` by outcome, which is the contrary reading. Source: b19/scope.

## 9. Observations not counted

| ID | Note |
|---|---|
| CLK-3, Info | Same actor and body under a second decide grant replays live and returns `operation-ref-reused` after restore: P/admission-ledger.ts:71-75,165-168. No second write (b06/clock K, b09/clock, [W]). |
| PV-2, Info | If an operator registers a grant whose ID equals a withheld pin, that ID appears in receipts and events. Needs operator cooperation and prior knowledge (b07/privacy I, [W]). |
| DER-T, Info | Replay accepts an earlier `createdAt` on derived rows; +1 ns is refused. Within the accepted act-time ceiling (b07/derived graded it Low, b13/parity Info; Info adopted). |
| Export depth, advisory | For seeded non-native histories, export can succeed where import then refuses with zero rows (b10/intake M, P/export.ts:243-294). Not shown on native history. Its probe is in the item result, not attached, not rerun by me. |
| D-1, Info | No backup guidance for a store holding bare Registry rows (3d). |
| LEG-U2, Info | Round-4 history U2 and round-5 Rbad are readable but refused on export and restore; valid prefixes transfer (b15/reach). Migration warning, not a regression. |
| Flow-Copies = F-V1, advisory | Views do not repeat the independent-copy caveat; the architecture documents state it (b08/flow, b14/projection). |
| Contract inventory | b02/contract lists ungraded gaps (no funding-influence rule, no portfolio snapshot, no per-candidate grant narrowing, no dedicated five-trigger campaign, §43 storage and evidence-domain integration partial). No probe; not graded here. |

Dismissed or superseded: b03/sealed's RP-4 doubt (helper only); b03/registry's "rule undocumented" (the rule is documented; only D-1 remains); the "one live-only rule" count (stale regex); b17/source's labelling of advice cases as recusal R2/R3 (they are RP-2 cases).

## 10. What is missing

- PV-1 rests on a single probe (b07/privacy, rerun [W]); no second, independently written probe exists for it. Every other counted finding has two independent item sources or a matched control written by a second item.
- Not rerun by me: probes that need a round-4 or round-5 build (J63 `basis.mjs`, `legacy/`, b04/registry history, b12/policy `measure.mjs`), the J62 probes, and b10/intake's script. Their results are the items'.
- Old probe sources not found by any item: b13, b14-cc4, cc6-probe, original CC-5, the §41 control library. Reconstructions are labelled above. b18/lifecycle's `f3.mjs` was not in its handed result.
- b08/views was source-flagged and incomplete; nothing here depends on it. b07/lifecycle is incomplete. b07/derived recorded three unexplained failures in mixed runs (160 pass / 1 fail, 21 / 1, 17 / 1) that did not recur in its smaller reruns; cause unconfirmed.
- Other item runs: one whole-project `npm test` reported 1969 tests, 1965 pass, 1 fail (`test/pg-client-socket.test.mjs:78`, Unix-socket `listen EPERM`), 3 skipped (b06/subject); broad runs timed out in b07/lifecycle and b04/collision; an unpartitioned PGlite rl3 was killed (exit 137) in b06/reach and b06/authority, while their sharded runs and [W] (39 s) completed. No whole-project pass is claimed.
- Not tested by anyone: native PostgreSQL, crash injection during assessment or review writes, concurrent search paging, migration of digest-only held entries, wall-clock timing behaviour.

## 11. Attached probes

The block at the end is an XZ-compressed JSON object, base64 encoded, mapping file name to source text. Its decoded XZ bytes have SHA-256 `60bcdc29797250232b3c3357d5236e8a836277a687aeef6347df0645e0927ec9`. Sources are verbatim from the item results named below.

```python
import base64, hashlib, json, lzma, pathlib
s = pathlib.Path('report.md').read_text()
b = s.split('<!-- PROBES-BEGIN -->\n', 1)[1].split('\n<!-- PROBES-END -->', 1)[0]
x = base64.b64decode(''.join(b.splitlines()[1:-1]))
assert hashlib.sha256(x).hexdigest() == '60bcdc29797250232b3c3357d5236e8a836277a687aeef6347df0645e0927ec9'
for name, text in json.loads(lzma.decompress(x)).items():
    assert '/' not in name and '..' not in name
    pathlib.Path('probes', name).parent.mkdir(exist_ok=True)
    pathlib.Path('probes', name).write_text(text)
```

Setup: in an empty directory, check the release as in section 2, check the candidate out as `T`, run `npm run install:offline && npm run build` in `T`, `ln -s T t`, and copy the extracted files beside `T`. The dependencies are vendored in the candidate.

| File | Finding | Source result (SHA-256) | Run from the directory holding `T` |
|---|---|---|---|
| `recusal-small.mjs`, `recusal-live.mjs` | RL-3-R-W | b04/recusal `756fd3ebac886dc2d124c1b1ef2e5811f63bfb81247a7f96bb23345bcbe383b8` | `node recusal-small.mjs`; `node recusal-live.mjs memory` (or `pglite`) |
| `clock-independent.mjs` | CLK-1 | b09/clock `0cf874cd9514b68a19cc734bce42ec46cade50cf97a2b2f270d933fa9308d09a` | `node clock-independent.mjs T all` |
| `expiry.mjs` | CLK-2 | b06/authority `50380e51ff8be96b2714bf2d981ac3a94036f55befe6c1ed899726bf2c6fd63a` | `cd T && node --input-type=module < ../expiry.mjs` |
| `cost.mjs` | POL-COST | b04/policy `6176c1800bf92b260553121aa42cf07ccacae09c5a46de4f66c92fd497e423b3` | `node cost.mjs` |
| `basis-criterion.js`, `basis-pin.js` | BAS-1, BAS-2 | b06/basis `14193136f18510544d721e4271e94d5af58ecd82e655874293d044386e7c5736` | `d=T/test/support/admission; sed '/^export function register/,$d' $d/r8-replay.mjs \| cat - basis-pin.js > $d/pin.mjs; node $d/pin.mjs` (same for criterion) |
| `evidence.mjs` | PV-1 | b07/privacy `0fbff317c10f3738ee99f9b4750628549384304ab94ef62ccda866cd8b706a27` | `cd T && node ../evidence.mjs memory seal` |
| `parity.mjs` | LG-1, DER-D | b13/parity `afe993d3bb856c31c9811ff323b723218e5b5d7db99446bbc50140499113f282` | `sed -e '/^export function register/,$d' -e 's@../../../dist/@./T/dist/@g' -e 's@"./fixtures.mjs"@"./T/test/support/admission/fixtures.mjs"@' T/test/support/admission/r8-replay.mjs > history.mjs; echo 'export {world,base,rp,ap,snapshot}' >> history.mjs; node parity.mjs` |
| `opening.mjs` | Flow-Review | b14/opening `17842116bca562e98f1269a6d62d780cf344b3cc4706c470303fc29a457b4759` | `cp opening.mjs T/ && cd T && node opening.mjs` |
| `recovery.mjs` | AR-1 | b19/recovery `7911aa6c1ec9fec5c7374c87b38e1048af45dcb5fb60b84186c6330d1007aaf9` | `node recovery.mjs` |
| `scope-exact.mjs` | AP-1 | b19/scope `d23e020dc86d45a238dad4066968b6ac8565cc90f02a7bc8977cdfddf1b79211` | `node scope-exact.mjs` |

Exit codes: the two recusal probes exit 1 (they assert the correct behaviour); the others exit 0 and print the behaviour quoted above. The pin and criterion probes write one scratch file into the disposable checkout; nothing else is modified. Probes for fixed findings are the unchanged J63 sources at `imd/verification/job6-3/imd-probes/` in khaed1/claude at `cc6d1ab8...`, run as that folder's report describes (`node rl3/rl3.mjs T memory`, and so on); the adapted variants are in the item results named in sections 3 to 5, whose SHA-256 values are listed in the two root results. The Info probes (CLK-3, PV-2) are in b06/clock and b07/privacy. The attachment follows the ledger.

## 12. Result ledger

First 12 hex digits of each item result's SHA-256; the full values are in the two root results, and all 50 matched when fetched [W]. The store address is `https://api.imd.fun/artifacts/<sha256>`.

b01/round6 `97eb23f915ab` · b02/contract `5cadaad28877` · b02/history `59a6b8db999a` · b03/collision `361d16cac59a` · b03/policy `f20ace71c413` · b03/recusal `119d99b92e9a` · b03/registry `0fae9f8ce93b` · b03/sealed `c77f3a7dcc6a` · b04/collision `58772845413b` · b04/policy `6176c1800bf9` · b04/recusal `756fd3ebac88` · b04/registry `f3712866e65e` · b04/sealed `ddeca6c986e6` · b05/advice `1d44e7593c6e` · b05/allowance `fede71acd71e` · b05/embedded `42b3610eb48d` · b05/intake `563e336d0a11` · b05/trigger `2959b431b18e` · b06/authority `50380e51ff8b` · b06/basis `14193136f185` · b06/clock `01fc5f643455` · b06/reach `2fc258c059fe` · b06/subject `89cc925ac46a` · b07/held `58a863a64d6c` · b07/privacy `0fbff317c10f` · b07/ledger `c44b97379813` · b07/derived `5f86b14dce19` · b07/lifecycle `0869d910f6df` · b08/baseline `9fd365604279` · b08/conformance `5513938f337a` · b08/views `dfaa41480eb5` · b08/flow `b80f70ce6ecc` · b09/clock `0cf874cd9514` · b09/subject `1a060636f985` · b09/basis `48fd0956fb44` · b10/intake `4d3b4c6df8c9` · b11/collision `f665528cbe9f` · b12/policy `03a875e45927` · b13/parity `afe993d3bb85` · b13/privacy `783b78050cc2` · b14/projection `126c1a33b95d` · b14/surface `10070473bec4` · b14/reassessment `250fe4b40127` · b14/opening `17842116bca5` · b15/reach `65d5b9398c2b` · b16/policy `b3b291e0ba0f` · b17/source `6932ced659d3` · b18/lifecycle `4f6f95c1b29f` · b19/recovery `7911aa6c1ec9` · b19/scope `d23e020dc86d`

<!-- PROBES-BEGIN -->
```base64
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
```
<!-- PROBES-END -->
