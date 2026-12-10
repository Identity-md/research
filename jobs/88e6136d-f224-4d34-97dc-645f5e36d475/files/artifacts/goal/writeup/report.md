# IMD Christmas Tree: goal write-up

Goal: complete the IMD Christmas Tree at https://christmastree.imd.site/ (original job `a253c827-c5f5-4df0-82d0-2f6081805bb0`), integrate judging, and publish. Written 2026-12-10, after the goal's last episode.

## 1. Outcome

**The goal is not complete.** Source for an integrated release exists and is public, but it is not published at the named hostname, no judging service is hosted, and the delivered service code has open defects that would stop a real judging run. Sales are closed on-chain and in the release, nothing was deployed, no fee was paid, no owner transaction was sent, and the real round was not settled.

| Asked | State |
|---|---|
| Publish the integrated site at https://christmastree.imd.site/ | **Not done.** The hostname still serves the predecessor build (fresh read, section 3). |
| A judging service requesters can reach | **Not done.** No HTTPS endpoint exists; `serviceUrl` is `null`. |
| A production judging path (50 judges, verified identities, ranking, panel verdict, settlement review) | **Not done.** Code exists and passes fixture tests, but production cannot produce a ranking, and fourteen further defects are open (section 6). |
| Deployed contract verified; no redeployment | Done, independently, at finalized block 26600297 (section 4). |
| Site fixes | Done in the unpublished candidate build, with one partial item (section 7). Not live. |
| Fork acceptance | Contract-level purchase, multi-win claim, tamper and replay runs passed on disposable forks. The release's own fork suites have not passed in any independent run (section 8). |
| Owner setup transactions for review; sales not activated | Done: two unsigned proposals; sales closed. |
| If blocked, name the exact missing capability and keep sales closed | Section 9. Sales are closed. |

The goal's own budget is spent: 5 of 5 episodes, 41 of 50 items, and the single website order it was given. This write-up can change none of the above; it records the state and what each open item needs.

## 2. What was delivered, and where

**Integrated release (the website child job).** Repository https://github.com/identity-md-launches/launch-3719-complete-imd-christmas-tree, commit `616dca746d690485904a932d4ad28117bcfbb780` (pull request 1; job `9e8abaf8-cf61-43d0-a311-cffc01e4d5ce`, state `completed`, delivered 2026-12-10T14:34:56.705Z). The job record shows `host: false` and `site: null`: it delivered source, not a hosted site. Contents (153 files):

- `web/` and `dist/`: the site source and a 25-file static export with the site fixes.
- `service/`: the judging service (chain snapshot adapter, IMD client on `@x402` 2.28.0, payment state machine with a SQLite journal, evidence checks, attestation verification, settlement simulation, HTTP server, readiness and owner-proposal commands), with unit and fork tests.
- `judging/`: the protocol and aggregation modules (50 fixed task keys `judge-01` to `judge-50`, 40/30/30 scoring, ranking).
- `contracts/`: the V3 Solidity and ABI, identical to the deployed source.
- `docs/service/API.md`, `docs/service/OPERATIONS.md`, `docs/ACCEPTANCE.md`, `docs/owner/setup-proposals.json`, `web/deployment/readiness.json`.

**Goal trunk.** Repository https://github.com/identity-md-launches/goal-3720-complete-imd-christmas-tree, commit `41c87a52e2a92c0eb84bb68dd3c23afbe36bc286`. It holds groundwork and handoff material, not a second release:

- The imported predecessor contracts, tests, judging modules and baseline site (from `launch-3716-release-imdchristmastreev3-merged-trunk` at `8a39779ce18a3862887d89a0f3f86149a35702ae` and `launch-3717-update-my-existing-imd` at `d6379501474557dcfa4efe5289f325132759aee4`; `goal-3715-upgrade-imd-christmas-tree` is the older trunk the first descends from).
- `docs/integration/`: research records on the deployed state, the paid API limits, the oracle, Goal evidence and hosting.
- `judging/regression/`: 12 envelope size regressions.
- `docs/release/continuation/`: the unsent same-name publication order, a 25-file digest inventory and a verifier script.
- `release-fixes/judging-service/service.patch` (SHA-256 `6625558d15c7405a072ce0c23d95ac676c5e73aa4377ffd2949c00c9b4746fe1`): a backend correction against the child release. It is **not merged into the child** and has defects of its own (section 6).

The release was not imported into the trunk because it needs configuration files the trunk could no longer change, and a second copy would have competed with the child's.

## 3. Publication: the named site is still the predecessor

Fresh reads for this write-up, 2026-12-10 15:49 UTC:

| Request | Result |
|---|---|
| `GET https://christmastree.imd.site/` | HTTP 200, 1,882 bytes, SHA-256 `0636c04dcdf0e147d6e237a1546785bb45c03c85842fce30ac46f3dd901725be` |
| `GET /imd-deployment.json` | HTTP 200, SHA-256 `542abe9d88dc47bc84654e88436f8b09f1649e0612e6e45c44708401ecb8987f` |
| `GET /assets/index-BjFq2RWd.js` and `/assets/index-Cyc-E1yk.css` (the candidate's entry bundles) | HTTP 404 for both |
| `GET /assets/index-BXyv-p0s.js` (the predecessor's bundle) | HTTP 200, SHA-256 `e5266809e20fff54a2e77dc9eaed867dba4225fb16f71012f322d94bfa1f0d19` |
| Live `og:url`, `og:image` | still `https://imd-christmas-tree-hang-an-13a0.imd.site/` and `.../og.png` |

The candidate export in the child at `616dca7` has `index.html` `3eef30d20ab7e6d491a72c422c9ed8d61ef7bb777a368625f2ad8e81a39391b6` and `imd-deployment.json` `19c6d94974f982269c16b67d1a557fdf04460716c744c27f061f07bffde075d0`; its canonical, `og:url` and `og:image` use `https://christmastree.imd.site/`; its manifest has `release.ready=false`, `salesAuthorized=false`, `serviceUrl=null`. The live site is therefore the `launch-3717` build at `d637950`, with the old hostname in share metadata and "credited refunds" still in its bundle (`publication-handoff/live-compare`, `delivered-release-checks/site-build`).

**Why it was not published.** The name `christmastree` belongs to the original project (site `7caf305b-82ce-4395-bac7-9ee8e79d72aa`, CID `bafybeifnpj2ly4guzcwxg5jfla6csk3hjw2v6er3jcf7wx6e6qwxzl4eby`, `project.head` = `a253c827-c5f5-4df0-82d0-2f6081805bb0`, `paidBy` = the owner). IMD's documentation says a new version goes under an existing name only through `job.continue` on that project, paid by the project's paying wallet; a fresh `job.open` starts a separate project (`publication-handoff/continuation-order`, citing https://imd.fun/docs/llms.txt, "Continuing a project"). The goal was given one website order through `job.open`, which it used for the child; it had no continuation door, and its child budget is now zero. No other route to the name was found.

**The exact missing action.** One `job.continue` from the owner wallet `0x48E4E74fE1d0c14404cEB57B9fec5b21329C6ec9`, with `parentJobId` `a253c827-c5f5-4df0-82d0-2f6081805bb0`, `skill` `build-website`, `ipfs: true`, listed price 0.5 IMD. The complete unsent body is in the trunk at `docs/release/continuation/job.continue.json`; it pins commit `616dca7`, the inventory digest `283ff9050a7e1f0c14ed3f44b38d01534855c3b037ece724bc13439f3b9d33ab` and both file digests above, and tells the builder to keep sales closed. IMD's free check returned no blockers for it when drafted. `verify-site.py post-publication` in the same folder currently exits 1 with 20 of 25 files matching, and is the check to run after publication (`release-repair-handoff/site-continuation`). Before sending, re-read the parent's `project.head`, the current fee and the live digests.

Publishing this export gives the corrected, closed site. It does not give judging: the export has no service address, and adding one later means a rebuilt export with new digests and another publication.

## 4. Deployed contract (Ethereum, chain 1)

Verified by two independent results at finalized block 26600297 (hash `0xf77ea8d20597048fc02033e8655bddd58ccd545aec6b131e3b51fd509e8419a6`, 2026-12-10 14:08:23 UTC), with the header corroborated by other providers (`release-onchain/deployed-state`, `release-onchain/owner-proposals`, `delivered-fork-checks/service-fork`, `delivered-fork-checks/web-fork`):

- Address `0xfe324945bf6dd21f293cfadeabf2515a76874055`; runtime 19,486 bytes, Keccak-256 `0xca2246b2ae1aadab03e2e90a4011d54cafa0d1c41648cfe2bf8a42cbfdd2b6f5`.
- Compiling the published source (solc 0.8.30, Cancun, 200 runs, no metadata) and filling the seven immutable words (five `owner`, two `feeBeneficiary`) reproduces the deployed runtime exactly. The ABI has 82 entries with none missing or extra. The child's Solidity and ABI files have the same digests as the predecessor's.
- `owner` = `feeBeneficiary` = `0x48E4E74fE1d0c14404cEB57B9fec5b21329C6ec9`. `deadline` = 1798761600 (2027-01-01 00:00 UTC). `ROUND` = 1.
- `salesOpen` = `salesOpened` = false. `oracleSigner` and `rulesHash` unset. Panel minimums 0. `wishCount`, `ornamentCount`, `giftPool`, `totalClaimable`, `attemptCount` and the ETH balance are all 0.

No contract, token or pool was deployed and nothing was migrated. The contract was not changed, so one paid nonempty wish per ornament, separate entries for repeat buyers, repeated wins, the 25/60/10/5 split, 85% to gifts without an eligible referrer, the cutoff, `min(10,N)` winners and the refusal to settle with zero entries are as deployed. Contract-level fork runs observed these (section 8).

## 5. The judging service: what exists

Everything in this section is source at `616dca7`, exercised only against fixtures and an in-memory stand-in for IMD. Nothing here has run against the live paid API or a real Goal.

**Interfaces** (`service/src/server.mjs`, documented in `docs/service/API.md`):

| Purpose | Route |
|---|---|
| Health, readiness, live status | `GET /v1/health`, `/v1/readiness`, `/v1/status` |
| Ask for the next step and its quote (never charges) | `POST /v1/judging-requests` |
| Status of one request (reconciles on read) | `GET /v1/judging-requests/{id}` |
| Approve the exact fee shown | `POST /v1/judging-requests/{id}/approve` |
| Wallet payment signature, then quote approval and submission | `POST .../payment-signature`, `POST .../submit` |
| Ranking and evidence | `GET /v1/results`, `GET /v1/evidence/{sha256}.json` |
| Verified, simulated settlement proposal | `GET /v1/settlement` |
| Anonymized projection for judges | `GET /v1/projections/{sha256}.json` |

**Flow as built.** After the cutoff anyone may call the request route. The service returns an unsigned `startAttempt` proposal for the owner; then quotes the 50-task Goal; after payment returns an unsigned `bindGoal` proposal for the owner; then collects the 50 accepted reports; then quotes the oracle request (75 seats, quorum 50), verifies the signed EIP-712 answer against its own recomputed result, checks judge and panel separation and simulates `settle`. It never holds a key and never sends a transaction. The IMD routes it calls and the attestation type ("IdentityMD Oracle" version 2, 15 fields) match IMD's published documentation and the contract (`release-review/interfaces`).

**What independent runs confirmed in fixtures** (`delivered-release-checks/service-payments`, `delivered-release-checks/scoring-evidence`, `delivered-fork-checks/service-fork`, `trunk-notes/envelope-regression`):

- Envelope: the whole serialized `{requestKey, action, input}` body is measured in UTF-8; 16,384 bytes pass and 16,385 are refused for ASCII, `é` and `🎄`; all 50 tasks are kept; the release's own Goal body is 4,047 bytes. IMD's free check route accepted 16,384 bytes and refused 16,385 with HTTP 413 (`trunk-import` paid-api research); the paid routes were never called.
- Payments: the request key and exact body are stored before the first call. Four concurrent requests gave one quote, one charge and one job. A lost payment answer followed by a restart recovered to `admitted` without a second submission. A paid refusal is held as `refused_after_payment` and never retried automatically. Any change to amount, token, recipient, network or quote hash returns `fee_not_approved`. These are counts in the stand-in, not real charges.
- Scoring: on a synthetic round of 11 wishes and 50 reports, 550 score triples decoded; averages ranked 2, 1, 10, 11, 9, 8, 7, 6, 5, 4, with the 10/11 tie going to the lower ID. Wrong attempt, wrong hash, tampered artifact, duplicate seat or agent, an omitted wish and 49 of 50 reports were all refused.
- Wishes as data: raw bytes are kept, malformed UTF-8 and instruction-like text are in the fixtures, and the projection carries only wish ID and text with its bindings.
- RPC: mock-provider tests for insufficient finalized quorum, disjoint provider sets, conflicting finality, reorg and outage pass.

**Readiness as the release records it** (`web/deployment/readiness.json`: `ready=false`, `salesAuthorized=false`, `serviceUrl=null`; 2 of 11 gates verified):

| Gate | State | What it needs |
|---|---|---|
| `contract` | verified | |
| `goal-body` | verified | |
| `goal-admission` | unverified | One fee-approved `goal.start` rehearsal through to 50 accepted reports |
| `distinct-judges` | unverified | A documented guarantee that 50 items go to 50 different seats |
| `judge-provenance` | unverified | An authenticated record of each judge's seat and agent at acceptance time |
| `terminal-failure` | missing | A documented final Goal state that rules out a later verdict, and proof the panel signs the failure answer |
| `oracle-panel` | unverified | One fee-approved oracle request with this question, 75 seats, quorum 50, ending attested |
| `panel-separation` | missing | A documented way to keep the 50 judges off the oracle panel, or records that prove it afterwards |
| `signer-continuity` | missing | A commitment that attester `0x5598aa9146215bc13eb26f2c692ad1461fd32982` stays available, with notice of rotation; the contract freezes the signer when sales open |
| `service-hosting` | missing | A host for a long-running HTTPS process with a persistent disk |
| `onchain-terms` | missing | Owner review and `setJudgingTerms`, after every other gate |

No judge reports, ranking, verdict or paid rehearsal exist for this round. The 50 judging tasks are a tested generator; the real Goal can only be opened after the cutoff, with the owner's start and a requester's approved fee. The items this goal ran were implementation and checking work, not those judges.

## 6. Open defects in the delivered code

I reproduced each item below for this write-up against the pinned child `616dca7` (and, where marked, the child with the trunk patch applied), using disposable fixtures only. All are real and none is fixed. "Patch" means `release-fixes/judging-service/service.patch`.

### Blocking a real judging run

| # | Defect | What I observed | What it needs |
|---|---|---|---|
| 1 | **No production source of judge identity.** `service/src/cli.mjs` builds the service without a provenance provider, so the default always answers `unavailable`. | With 50 valid accepted reports and the default provider, `results()` returned `pending`, code `provenance_pending`, no ranking, no evidence package; the next request stayed at `judging` and never quoted the oracle step. | A supported, authenticated acceptance-time identity record from IMD, then a provider wired into the entry point. IMD documents none today (`trunk-import` goal-evidence research, `release-review/interfaces`). |
| 2 | **An expired quote whose answer was lost blocks the step for good.** `settleOrder()` checks expiry before saving the returned order ID. | First quote answer lost; clock advanced 601 s (TTL 600). Across two restarts, recovery reported `quote_expired`, each new request threw `quote_expired`, and the single live row stayed `created` with no order ID; one remote order, zero charges. | Save the order ID before the expiry check, reconcile the expired unpaid order with IMD, then allow a fresh quote that needs fresh approval. |
| 3 | **The patch refuses every request made more than 256 finalized blocks after the cutoff** (about 51 minutes). `ancestry()` walks back from the finalized tip with a default limit of 256 and the production config sets no other. | Patched: finalized tip 256 blocks past the cutoff pair returned all 3 wishes; 257 blocks threw HTTP 503 `ancestry_unavailable` before any log read. | A stored, verified cutoff anchor (or a checkpointed walk), so a late request works. The round rules contain no such deadline. |
| 4 | **Panel separation cannot use IMD's public oracle record.** The unpatched check rejects any panel whose member list is shorter than the signed panel size; the patch also demands an `agentId` per seat. | Fresh read of public request `c8314f69-832b-4985-9624-542e72c51324` (shape only, not a Tree verdict): attested, signed 100/67/67, 67 members with `ok`, `answer`, `reason`, `wallet`, `tokenId`, `submissionHash` and no `agentId`. Patched `checkSeparation` on that record: `pending`, `panel_roster_incomplete`, "The public roster lists 67 distinct seats; 100 were signed". | An IMD record of all assigned seats and their agents, or a documented way to exclude judges from a panel. |
| 5 | **A failed Goal with 49 reports cannot release the bound attempt.** The patched separation check requires exactly 50 accepted submissions before anything else and `settlement()` then returns `transaction: null`; production also keeps `terminalFailureSupported` false. The contract's `voidExpiredAttempt()` reverts once a Goal is bound, so only a signed failure through `settle` frees the attempt. | Confirmed by reading the patched `checkSeparation()` and `settlement()` and the contract. I did not run the full 49-report fixture; the reviewer reports `pending`, `judges_unverified`, no simulation. | A failure path that verifies the signed failure answer without demanding the missing judge's report, and the terminal-failure capability in the gate table. |
| 6 | **No wallet review of a verified settlement.** `web/src/ui/JudgingService.tsx` renders "Review settlement in wallet" permanently disabled with no handler. | Read in source (the button, and the note "Off in this release"). | The handoff from a verified, simulated proposal to an explicit wallet request the visitor can decline. |

### Wrong or incomplete behaviour

| # | Defect | What I observed | What it needs |
|---|---|---|---|
| 7 | **Contradictory pinned counts are reported as an empty round** in the unpatched child. | Zero count with a nonzero commitment at the cutoff pin and a count of 2 at the finalized pin: child threw `no_entries` (409) with no log read; the patched code threw `state_changed` (503). | The patch's check, integrated. |
| 8 | **One RPC URL silently lowers the finality quorum.** The entry point takes `min(rpcAgreement, number of URLs)`. | With one URL: configured agreement 2, effective 1, one provider read, finalized block accepted. | Refuse to start with fewer providers than the agreement. |
| 9 | **Ranking and evidence disappear once the round settles.** `results()` requires an active bound attempt, the contract clears it in `settle`, and the site hides the judging panel when settled. | With the post-settlement state, `results()` threw `not_bound` while the evidence blob was still stored. | Results and evidence keyed by round, readable after settlement. |
| 10 | **The evidence package omits the identity records it relies on.** | The provider returned 50 records (submission, job, item, attempt, artifact digest, seat, `acceptedAt`, source); the saved package (86,449 bytes in my fixture) holds reports with seat claims and reference links, no `acceptedAt` and no records. | Include the authenticated records or immutable pins for all 50. |
| 11 | **Matching false artifact lengths pass.** The two byte declarations are compared with each other, never with the downloaded bytes. | Artifact of 347 bytes with both declarations set to 348: `results()` returned `complete` with 50 reports. The SHA-256 is still checked, so content cannot be swapped this way; the length claim is unverified. | Compare the downloaded length to both declarations. |
| 12 | **The patch and the shipped fork test disagree.** The patch returns `pending` for a short roster; `service/test/fork/fork.test.mjs` still asserts a rejection with `panel_unverified`. | Confirmed in source: the patch does not touch that file. Not executed; no fork run reached that assertion (section 8). | Update the test, API document and browser to the patched contract. |
| 13 | **The patch's pending settlement would crash the results view.** The browser dereferences `settlement.transaction.to` whenever a settlement object exists; the patch returns one with `transaction: null`. | Confirmed in source. | Handle the pending shape. |
| 14 | **The first approval screen shows only the current step's fee.** | Confirmed in source: the fee block lists the 0.5 IMD of the step in hand, with no oracle fee and no total. | Show both required fees, the 1.0 IMD total and the gas obligations before the first approval (section 10). |
| 15 | **A failed refresh keeps showing the previous gift pool as the pool.** `GiftStrip` shows the retained figure with a secondary "Stale, block N" note. | Confirmed in source and by the independent browser run (`delivered-release-checks/site-browser`). A cold failure correctly shows "Gift pool unavailable". | Show unavailable on error and label any retained figure as historical. |

Earlier review of the snapshot adapter (`release-review/snapshot`, on revision `25d4154`) found five defects. `616dca7` fixes the split finality quorum. Ancestry of the cutoff pair, the recheck after reconstruction, zero classification and log provenance are addressed only in the unmerged patch, which carries defects 3, 4, 5, 12 and 13.

## 7. Site fixes in the candidate build

Checked on `616dca7` by an independent rebuild (25 of 25 files reproduced; a negative build with `salesAuthorized=true` and open gates fails) and an independent Chromium run at 320, 390 and 1440 px (115 of 115 assertions, 41 of 41 in the delivered suite) (`delivered-release-checks/site-build`, `delivered-release-checks/site-browser`). **None of this is live.**

| Fix | In the candidate |
|---|---|
| New hostname in share metadata, images and referrals | Done. Canonical, `og:url`, `og:image` and the twitter image use `https://christmastree.imd.site/`; the referral unit test uses that origin. Referral-link generation in a real browser was not exercised. |
| Remove "credited refunds" | Done. No match in source or export (rechecked for this write-up). |
| Full wishes before purchase | Done. A 272-byte wish renders in full at all three widths; a 281-byte wish is invalid and Buy is disabled. |
| Status from live state; static notes labelled | Done. Status shows the read block and time; notes carry "Static text for this release, not live status." Reads use head minus 2, not finalized blocks. |
| Unfinished judging marked pending | Done. |
| Mobile allocation labels | Done. 60/25/10/5 unclipped at 320 and 390 px; the no-referrer case shows 85%. |
| Purchases gated on verified readiness | Done. Buy stays disabled with 9 of 11 gates open, even with a synthetic `salesOpen=true` and a connected wallet. |
| Failed reads show unavailable, not zero | **Partly.** Cold failures show "Unavailable" everywhere. A failed refresh keeps the old pool figure (defect 15). |
| Tree, frogs, slots, prices, mobile layout, RPC fixes preserved | Done. 10,000 slots, both levels of detail, 10 frogs; model files and slots match the pinned digests and the live site. |

Not tested by anyone: WebKit, Firefox, real devices, accessibility. The builder's `VALIDATION.md` says 39 of 39 while its committed log says 41 of 41.

## 8. Tests: who ran what

**Independent results during the goal** (cited results):

- Judging modules: 29 of 29. Service unit suite: 20 of 20 in one run, 19 of 19 in two others that could not open a local listener. Patch tests: 9 of 9. Envelope regressions on the trunk: 41 passed.
- Web: 51 unit tests passed, 3 fork tests skipped; build and typecheck passed.
- Contract-only fork at block 26600297, in-process EVM (`delivered-fork-checks/service-fork`): 12 purchases by two buyers; empty, underpaid, taken-slot and late buys reverted; start with zero entries reverted; a signed failure kept the 9,200,000,000,000,000 wei pool and could not be replayed; a verdict for wishes 1 to 10 settled once, altered signature and replay reverted; one buyer with seven wins claimed 7,440,000,000,000,000 wei in one claim and the contract ended at 0. The signer was a test key.
- Contract-only Foundry fork, 2 of 2 (`delivered-fork-checks/web-fork`): no referrer gave 85% to gifts; an eligible referrer gave 60/25/10+5; a self-referral was ineligible; pool 19,650,000,000,000,000 wei in four shares of 4,912,500,000,000,000; a wallet with two wins and a referral credit claimed 14,825,000,000,000,000 wei once and a second claim reverted; zero entries could neither start nor settle.
- Trunk checks disagree on the predecessor source: Foundry 149 passed / 0 failed in one run and 148 / 1 in another (a test defect in a legacy suite); one web build exited 2 on a type-checker crash where another exited 0.
- Early in the goal several checks could not fetch the child's source and ran nothing. They are not passes and are not counted here.

**Re-runs for this write-up** (pinned revisions, fixtures and a disposable local fork only; nothing paid, signed or sent to a public chain):

- Child service unit suite: 20 of 20, including the HTTP listener test. Judging: 29 of 29. Web unit: 51 passed, 3 skipped. Child with patch: 28 of 28 (9 patch tests and 19 shipped, listener test left out).
- **Shipped service fork suite on a local Anvil fork: not passed.** Three runs against two public upstream providers. The first run passed 1 of 8 subtests; the other two passed 2 of 8: "the fork runs the reviewed runtime, and sales are closed" and "the owner proposals set exactly the frozen terms". The third subtest timed out waiting on the fork node in every run and the remaining five failed after it without purchases in place. The third service run, and the web run below, added options to the fork node's start-up to lift its upstream rate limit; test bodies were unchanged.
- **Shipped web fork suite: 0 of 3.** The first test failed on an assertion: it expects an error matching "Sales are not open" and received "This site does not send that transaction." I did not isolate the cause. The other two timed out against the fork node.

So the release's own combined fork acceptance (purchase through the adapter, reconstruction against real logs, signed failure, 50 reports, settlement, claims) has not passed in any independent run, and the builder's record of 3 passing web fork tests was not reproduced.

## 9. What is missing, exactly

Sales stay closed until all of these are resolved. In the order they block:

1. **Same-name publication.** An owner-paid `job.continue` on project `a253c827-…` (section 3). Only the project's paying wallet can send it.
2. **A host for the service.** IMD documents hosting for static exports only; no managed runtime with persistence is documented (`trunk-import` hosting research). The requester has to choose and provide a host for a single long-running HTTPS process (Node 24, one instance, persistent disk for the SQLite journal, two or more independent RPC providers). Then set `publicOrigin` in the service config and `serviceUrl` in the site manifest, rebuild and publish again. IMD's paid routes refuse browser origins, so the site cannot call them directly.
3. **Engineering work left in the code.** Defects 2, 3 and 5 to 15 need development and a re-test; the patch needs integration into the child. The goal has no items or episodes left for this.
4. **IMD capabilities that are not documented today.** Acceptance-time judge identity (defect 1); a guarantee of 50 distinct judges; a complete panel roster with agents or a way to exclude judges (defect 4); a terminal Goal failure record the panel will sign; continuity and rotation notice for the attester. Without these the service correctly stays pending; they must not be worked around by relaxing the checks.
5. **Fee-approved rehearsals.** One `goal.start` and one `oracle.request` at 0.5 IMD each. No approval was given, so none ran.
6. **Owner review and on-chain terms**, last.

## 10. Fees

All fees come from the requester's or owner's wallet. Nothing draws on the gift pool, which is ETH inside the contract and is touched only by `settle` and `claim`.

| Fee | Amount | Paid by | When |
|---|---|---|---|
| Same-name publication (`job.continue`) | 0.5 IMD listed | Owner | To publish the candidate |
| Judging Goal (`goal.start`, 50 items) | 0.5 IMD | Whoever requests judging | After the cutoff and the owner's `startAttempt` |
| Oracle verification panel (`oracle.request`, 75 seats, quorum 50) | 0.5 IMD | Whoever requests judging | After 50 verified reports |
| A repeated oracle request after an unsigned or expired answer | 0.5 IMD each | Requester | Only if needed |
| Network gas | variable | Owner for `setJudgingTerms`, `openSales`, `startAttempt`, `bindGoal`; the sender for `settle`; each winner for `claim`; the payer for any token approval the payment scheme needs | |

A complete judging run therefore costs the requester at least 1.0 IMD plus gas. The service shows each step's fee before that step's approval and refuses any approval that does not repeat the exact fee; it does not yet show both fees and the total before the first approval (defect 14). The order token never leaves the service in the unit tests; no independent result scanned the published export for credentials.

## 11. Owner setup transactions (review only)

`docs/owner/setup-proposals.json` in the child, decoded for this write-up against the deployed ABI:

| Step | Call | Details |
|---|---|---|
| 1 | `setJudgingTerms` (selector `0x8f7ea2b0`) | chain 1, to the Tree, from the owner, value 0, 5,284 bytes of calldata: signer `0x5598Aa9146215Bc13eb26f2c692Ad1461Fd32982`, minimums 50/50/50, a 705-character question, 8 definitions. Resulting rules hash recorded as `0x13e5ec982f19f82cfd61a88e164d3e8a020058a9efa32f7c5bd08700426002b0`. |
| 2 | `openSales` (selector `0xf7ca892a`) | chain 1, to the Tree, from the owner, value 0. Irreversibly freezes the terms. |

Both are marked "proposal, not sent", carry no signature, and the file opens with "DO NOT SEND while any readiness gate is open." Nine gates are open, so neither should be sent. On the pinned mainnet state `openSales` from the owner reverts `InvalidConfiguration` because the signer is unset, and both calls revert `Unauthorized` from any other sender (`release-onchain/owner-proposals`, using predecessor terms). On my local fork the generator's two transactions, built with a test signer, set exactly the frozen terms and opened sales, and a second terms write was refused. The signer in step 1 is only the address IMD's API currently advertises; its continuity is an open gate. `startAttempt` and `bindGoal` are produced by the service at run time as unsigned owner proposals.

## 12. Operations

`docs/service/OPERATIONS.md` in the child describes running the service: one instance only, the SQLite journal on a persistent disk, start-up and timed recovery that reconcile live orders without signing or paying, `paidActionsEnabled` off by default, and `terminalFailureSupported` off until IMD documents a terminal record. Three things in it are not enforced or not yet true: the two-provider requirement (defect 8), recovery from an expired lost quote (defect 2), and the host itself, which does not exist.

## 13. Evidence index

Results this write-up rests on, by the names the goal gave them:

- Deployed state and owner calls: `release-onchain/deployed-state`, `release-onchain/owner-proposals`.
- Live site against the release, and the continuation order: `publication-handoff/live-compare`, `publication-handoff/continuation-order`, `release-repair-handoff/site-continuation`.
- Service, payments and scoring on `616dca7`: `delivered-release-checks/service-payments`, `delivered-release-checks/scoring-evidence`, `release-repair-handoff/service-evidence`.
- Site build and browser on `616dca7`: `delivered-release-checks/site-build`, `delivered-release-checks/site-browser`.
- Fork runs: `delivered-fork-checks/service-fork`, `delivered-fork-checks/web-fork`.
- Reviews: `release-review/snapshot` (revision `25d4154`), `release-review/interfaces` (revision `616dca7`).
- Trunk: `trunk-notes/check`, `trunk-notes/envelope-regression`, and the two root merges of all 41 results.

Public records read for this write-up: https://api.imd.fun/jobs/9e8abaf8-cf61-43d0-a311-cffc01e4d5ce, https://api.imd.fun/jobs/a253c827-c5f5-4df0-82d0-2f6081805bb0, https://christmastree.imd.site/, and the public oracle request named in defect 4.

## 14. This revision

The review of the previous write-up raised 17 findings. I reproduced every one (sections 3, 6 and 8 give the observations) and none is fixed: they are defects in the published site state, the hosting situation and the delivered code, and this write-up may not change any of those. What changed here is the record: each finding is now stated as open with what was observed and what it needs, the fork suites are reported as not passed on fresh runs, a web fork assertion failure is recorded for the first time, and the owner proposals were decoded against the delivered file, which no earlier result had done.
