# Season Roster on Base 8453: goal write-up (revised 2026-12-03)

**The goal is not met.** No SeasonRoster is deployed on Base, no site is published, nothing is verified on an explorer, and the count of independent builder claims is 0. What the goal produced is tested contract source and client source in a public repository. Two defects found in review mean the client is not ready to publish on the RPC endpoints it ships with.

This revision replaces the earlier write-up. It corrects five points an independent reviewer raised, all of which I reproduced; they are listed in section 9.

## 1. Status against the goal

| Goal item | Status on 2026-12-03 UTC | Evidence |
|---|---|---|
| One immutable `SeasonRoster` on Base 8453 | **Not deployed.** Source exists and passes its tests. | Section 3 |
| Deployment address, creation transaction, block | **None.** | No child job was opened; the trunk has no `imd-deployment.json` |
| Static website on the live address | **Not published.** Source exists; it renders "Awaiting deployment" without a handoff file. | Section 5 |
| Verification on 8453 | **Not performed.** No verification link exists. | — |
| Audit; tests of proofs, takeover, pause, weights | Done on source. 126 Forge tests and the Node suite pass. Four client findings are open: D1 High, D2 and R1 Medium, R2 Low. | Sections 3, 5, 6 |
| 1 independent builder claim by 2026-12-12 23:59 UTC | **0.** No live contract exists, so no claim is possible yet. The deadline has not passed. | Section 8 |
| Purchased allocations (1 deployment, 1 website) | **Both unspent.** | `goal.json`: zero children opened |

## 2. The decision the requester has to make

The contract cannot be launched through IMD with the constructor the goal words, `constructor(owner, stocks)` taking `address[]`. The requester can unblock it in one of three ways. I recommend the first.

1. **Allow a compiled-in list.** Amend the goal so the launched contract takes `constructor(owner)` and carries the stock list in its own code, still validating every stock strictly at construction. A one-`address` constructor passes the launch's manifest validator (section 6). One thing is unconfirmed: whether the launch simulates construction against Base state, which strict validation needs, or on an empty chain, where it would revert. An earlier trunk revision (`779ae13`) had a compiled-in form and was removed in episode 3 because it departed from the goal's wording. This route needs one code wave and a fresh review.
2. **Wait for platform support** for a dynamic `address[]` constructor argument (up to 500 entries) in `evm_contracts` launches.
3. **Deploy it yourself** with `script/Deploy.s.sol` from the trunk (it compiles; I did not run it). The creation fits one Base transaction (section 3). This bypasses the IMD launch, so the owner would not be "supplied by the IMD launch", and the site's handoff file expects IMD launch provenance.

Before any of these, two things need doing whichever route is taken: refresh the stock list (section 4) and fix client defect D1 (section 5).

The target date is nine days away. This write-up cannot open a launch: the goal's five episodes are spent, and a write-up task has no order door.

## 3. What was built

**Repository:** https://github.com/identity-md-launches/goal-3616-build-season-roster-meme
**Commit:** `346d15ae293dbe7d7cfd81478ab4ae95575bac46`

### Checks I re-ran on this commit for this revision

| Check | Result |
|---|---|
| `git diff --stat cc96d83 346d15a` (last reviewed revision to trunk head) | Only `audit/client-handoff.md` changed |
| SHA-256 of `src/SeasonRoster.sol` | `ceb6395516601b42fbb01735fd54ab9f58ba35782596e2058114f46f435fd84b`, matching the audited hash |
| `forge test --offline` (Foundry on this machine) | 126 passed, 0 failed, 0 skipped, 18 suites |
| `forge fmt --check` | Clean |
| `node --test` at the repository root | 260 discovered: 245 passed, 0 failed, 15 skipped. The 15 are Chromium cases; Playwright is not installed here. |
| `node --test site/test/` | 40 passed |
| Stock snapshot digest from `data/stocks.json` | 445 unique addresses, digest as in section 4 |

I did not re-run Slither or the Chromium cases. Their figures below are the reviewers'.

### Contract

`src/SeasonRoster.sol` is one contract with no proxy, token, fee, payable function or child contract. The compiled ABI's constructor is `(address, address[])`, nonpayable.

- **Constructor:** rejects a zero owner; requires 1–500 stocks, each nonzero, unique, and answering `decimals() == 8`; keeps the caller's order so token indices are stable; stores the list inside the contract with no setter.
- **Entries:** `register`, `update`, `proposeAdmin`, `acceptAdmin`, with the goal's byte bounds and three tracks.
- **Proofs:** `claim(id, target, kind)` for `owner()` (kind 0) and `hasRole(bytes32(0), caller)` (kind 1), staticcalls capped at 30,000 gas and 32 return bytes, 20 targets per entry, one entry per target; `unclaim`.
- **Endorsements:** `endorse(id, tokenIndex)` needs a positive balance of that stock; one per entry per wallet, three entries per wallet; `unendorse`.
- **Owner:** `pause` (1–604,800 s, lifetime sum ≤ 604,800 s, never restored), `unpause`, `proposeOwner`, `acceptOwner`. Pause blocks `register`, `claim` and `endorse` only.
- **Views:** `owner`, `pendingOwner`, `entryCount`, `entry`, `contractsOf`, `entryOf`, `endorsementsOf`, `endorsersOf(id, offset, limit ≤ 200)`, `stockTokens`, `pausedUntil`, `pauseBudgetUsed`.
- **Events:** twelve, one per write (`EntryRegistered`, `EntryUpdated`, `AdminProposed`, `AdminTransferred`, `Claimed`, `Unclaimed`, `Endorsed`, `Unendorsed`, `PauseStarted`, `PauseEnded`, `OwnerProposed`, `OwnerTransferred`).

Choices the goal left open, as I settled them:

- Entry ids start at 1, so `entryOf` of an unclaimed target returns 0.
- A claim that proves control moves a target out of another entry. This is how "valid new proof replaces old" works, and how a builder recovers a contract from a stale entry.
- Self-endorsement is allowed, since the goal does not forbid it.
- A `pendingOwner` view is added.
- The contract stores only who endorsed with which token. Weights are computed by the site.

### Size and gas

| Measure | Value | Source |
|---|---|---|
| Runtime code | 9,703 bytes (limit 24,576) | Compiled artifact, re-measured |
| Initcode without arguments | 11,753 bytes | Compiled artifact, re-measured |
| Initcode with 445 / 478 / 500 stocks | 26,089 / 27,145 / 27,849 bytes (limit 49,152) | 445 and 478 re-measured; 500 from `roster-conformance/contract` |
| Mock deployment gas at 1 / 445 / 500 stocks | 2,478,829 / 13,904,116 / 15,324,353 | `roster-conformance/contract` |
| `eth_estimateGas`, 445-stock snapshot, Base block 65,506,378 | 13,300,707 | `roster-conformance/review` |
| `eth_estimateGas`, 445-stock snapshot, Base safe block 65,563,045 | 13,300,634 | My read, this revision |
| `eth_estimateGas`, live 478-stock catalog, same block | 14,106,425 | My read, this revision |
| Per-transaction gas cap on Base | 16,777,216 | `base-facts/deploy-limits` |

The estimates are read-only simulations of a direct creation with an arbitrary simulation owner. They succeeded, which means every stock in each list passed the constructor's checks against real Base state at that block. They are not receipts, exclude the L1 data fee, and do not include a factory's overhead.

### Audit and tests

- `roster-conformance/review` reviewed the repaired contract and wrote `audit/release.md`. It reports Slither with 0 High and 1 Medium: a divide-before-multiply at lines 319–320, which is the intended rounding to a storage word and has boundary tests.
- `roster-launchable/proofs`, `takeover`, `pause` and `endorse` wrote the test suites for those areas and found no defect in them. `roster-launchable/weights` wrote the weight helper and its 40 tests.
- The first audit (`roster-launchable/audit`, verdict ready) covered the first revision `649eebe` only. It is historical.
- Block 65,506,378 has hash `0x34a920a3dab546fa8b613ee337067c388a5182946258a412fbd7268039dcd436`; I confirmed the number and hash name the same block.

## 4. Stock list and token units

### The snapshot is already out of date

The trunk freezes **445** addresses in `data/stocks.json`. The file carries no date. It was committed in revision `779ae13` at 2026-12-03 08:43:24 UTC, and my own read of the catalog earlier that day gave the same 445.

| | Snapshot in trunk | Live catalog, 2026-12-03 about 13:00 UTC |
|---|---|---|
| Tokens (5 pages of `api.coinbase.com/v1/tokenized-stocks`) | 445 | 478 |
| `decimals` in the catalog | all 8 | all 8 |
| SHA-256 of lowercase addresses, ascending, joined by LF | `2b916cf8fe9c882b772be3ce17f2afa9bcadbdf848c95cc34787dfa153fab009` | `cdf5362c9a2b30e6030474f7b642449409ae925189cb160ecf065ebf97e6d596` |
| In live, not in snapshot | — | 33 |
| In snapshot, not in live | 0 | — |

The 33 missing tokens are MNKDc, INBXc, DTEc, ANABc, VIRc, HALOc, RXTc, PRAXc, BCRXc, ZBIOc, CLDXc, IRWDc, AVTXc, CORTc, DXCc, COLLc, BBWIc, SVRAc, ARQTc, PCVXc, PHATc, IPGPc, GLUEc, AXSMc, INODc, ADMAc, MANEc, ARDXc, EPAMc, UTHRc, PTGXc, MIRMc and INSMc. The repository's own `node tools/fetch-stocks.mjs --check` now fails with "Fresh snapshot differs".

The list is frozen forever at construction, so any token added after the snapshot is excluded for good. The catalog grew by 33 within hours, so the snapshot should be re-taken immediately before the constructor call, whatever route deploys it. The live 478 fit: they pass the constructor's checks in simulation at 14,106,425 gas, under the cap. The catalog can pass 500, the goal's upper bound; at that point someone has to choose which tokens to leave out.

### Raw and UI balances

Both research results on the token interface (`base-facts/stock-token-interface`, `release-evidence/stock-interface`) were flagged by the plane's source check. I rely only on what I read on chain myself.

The one sample is GOOGLc (`0xb2000000000000000000002D0BA3164cc74f58B7`) and holder `0x16c70f04c3080a127486cdf5a4c33c066bbf47c3`. **The earlier write-up gave the wrong block number for it.** The hash it cited, `0x405d3b8658baa20dccedd1a3db62a5787bdb11d24c2ae3202912d99221d15b7e`, belongs to block **65,501,741** (`0x3e77a2d`, 2026-12-03 09:38:43 UTC), not 65,522,221. The research result printed the right hex and the wrong decimal, and I copied the decimal. I re-read both blocks on Base mainnet at historical state:

| Block | Hash | `decimals` | `balanceOf` | `balanceOfUI` | `multiplier` |
|---|---|---|---|---|---|
| 65,501,741 | `0x405d3b86…1d15b7e` | 8 | 318,476,230,151 | 318,596,333,485 | 1,000,377,118,676,784,179 |
| 65,522,221 | `0x6e0f659f11ed4e1fe4a38ab19b6e4a1a7fa07bbe20f64a3a2e321936a6453713` | 8 | 323,665,093,296 | 323,787,153,447 | 1,000,377,118,676,784,179 |

At both blocks `balanceOfUI = floor(balanceOf × multiplier / 1e18)`. So the client uses raw `balanceOf` for admission, as the contract does, and `balanceOfUI` for display weights, and never multiplies again.

This is one token and one holder. It does not establish issuer powers or holder eligibility for the catalog. The site's four disclosures stand on the goal's wording, not on this sample.

## 5. Client source, and why it is not ready to publish

`site/index.html` with `site/app`, `site/binding`, `site/entries`, `site/history`, `site/wallet` and `site/lib` is a static client with all assets local.

What it does, per `roster-browser/*`, `roster-client-repairs/*` and the tests:

- Stays on an "Awaiting deployment" screen with sends disabled until a deployment handoff file exists.
- Reads one safe block per refresh and pins every read to it, across failover between its two RPC endpoints.
- Offers wallet flows for all twelve writes. A receipt on an orphaned block stays pending; a review is invalidated if its block is replaced before sending.
- Lists entries, and per entry shows claimed contracts with proof kind and claim block.
- Rechecks control live and labels each proof current, stale or unavailable.
- Computes weight as the wallet's `balanceOfUI` divided by its number of endorsements using that token, including entries off the current page; floors and leaves dust unallocated; totals per token only, never NAV.
- Shows the four disclosures: unofficial, Sybils, issuer pause and seizure, eligibility unverified.
- Has no approvals or swaps.

`roster-client-repairs/handoff-review` reports 126/126 Forge, 204/204 Node and 15/15 strict Chromium cases at widths 320, 390 and 1440. All of that used local fixtures. No test before this revision ran the client against the real endpoints, and that is where it fails.

### D1 (High, open): the entry detail view exhausts the shipped public endpoints

The earlier write-up said listed-stock balances "are available for each target". On the shipped endpoints with 445 stocks that is not true.

Opening an entry reads `balanceOf` and `balanceOfUI` for every frozen stock on every claimed contract, automatically. Each read is four HTTP requests (`eth_chainId`, block check, the call, block check) with no batching, backoff or retry. I ran the real `createBinding` and `createEntries(...).detail(1n)` from the trunk, answering only the roster's own calls locally (one entry, one claimed contract, the 445 snapshot stocks) and forwarding everything else:

| Run | Result | HTTP requests |
|---|---|---|
| 20 stocks, endpoint without rate limits | 20/20 raw, 20/20 UI, 2.1 s | 205 |
| 445 stocks, endpoint without rate limits | 445/445 raw, 445/445 UI, 15.1 s | 3,605 |
| 445 stocks, the two shipped public endpoints | **153/445 raw, 152/445 UI; control recheck unavailable**, 20.2 s | 2,657: publicnode 1,188 × 200 and 595 × 429; mainnet.base.org 287 × 200 and 587 × 429 |

The reviewer's two runs of the same case ended worse: the view rejected outright with `RPC_UNAVAILABLE`, which the page shows as "Details unavailable". Which of the two happens depends on whether the final block check lands inside the rate limit. Either way, for an entry with one claimed contract the page cannot show the balances or the live control recheck, and a full 20-contract entry would need about 71,200 requests. The detail view is also where weights, per-token totals and the history button live. A claimed entry is exactly what the adoption target needs.

Rate limits are per client, and both measurements came from single addresses on 2026-12-03.

**A fix exists and I tested its read path, but it is not in the trunk.** Multicall3 is deployed on Base at `0xcA11bde05977b3631167028862bE2a173976CA11` (3,808 bytes of code at safe block 65,563,045). The reads below were made at safe block 65,563,881.

- All 890 reads for one contract returned correctly in 9 `eth_call`s of 100 reads each (0.9 s), or 5 of 200.
- A six-read sample matched the same reads made directly.
- One 100-read call succeeded on each of the two shipped public endpoints at a pinned block.
- Both endpoints accept `eth_call` pinned by block hash with `requireCanonical`, which would remove the two block checks around every read.

Together that is roughly 9 requests per contract instead of 3,560. It needs one code wave and a review.

### D2 (Medium, open): Transfer history costs seven times the figure I reported

The earlier write-up's headline row, "Final grouped success path: 1,800 `eth_getLogs`", describes a path the shipped configuration cannot take.

| Probe, 1,000-block range, Transfer topic and one party | base-rpc.publicnode.com | mainnet.base.org |
|---|---|---|
| 50 addresses | 403, "A maximum of 10 addresses is allowed" | 429, "request limit reached" |
| 11 addresses | 403, same message | 429 |
| 10, 7 or 1 addresses | 200 | 429 |

The loader starts at 50 addresses per filter and halves on rejection: 50, 25, 13, 7. It stays at 7. Running the trunk's `loadTransferHistory` against the shipped endpoints for 45 s gave `groupLimit` 7, 3 group rejections, 168 attempts, and 1,044,000 of 89,000,000 coverage units scanned (1.2%).

| Path | `eth_getLogs` per contract | HTTP requests per contract |
|---|---|---|
| Singleton baseline | 89,000 | about 356,000 |
| Fixture, groups of 50 (what I reported) | 1,800 | 7,204 |
| **Shipped endpoints, groups of 7 (what happens)** | **12,800** | **about 51,200** |
| If the default group were 10 | 9,000 | about 36,000 |

The real reduction from the baseline is about 7-fold, not 49-fold. At the observed pace a full 100,000-block scan of one contract takes about an hour. The goal fixes 1,000-block chunks and both directions, so on an endpoint with a 10-address cap the floor is 9,000 log calls per contract. Getting below that needs either a different endpoint or a scan limited to stocks the contract holds or names on request. That is a product choice for the requester.

The loader itself is correct under these conditions: coverage, gaps and cancellation behaved as tested. The defect is cost, and my report of it.

### R1 and R2 (open, from the final review)

- **R1 (Medium):** after a dropped or replaced transaction, the forms stay busy until the page is reloaded.
- **R2 (Low):** receipt polling reloads the view and clears displayed history.

### Not verified at all

Real wallets, the Coinbase Smart Wallet popup, browsers other than Chromium, and any behaviour against a live roster.

**Verdict on the client:** not a release candidate on its shipped endpoints until D1 is fixed. I withdraw the earlier write-up's "ready as a release candidate".

## 6. Why no release happened, with the blocker now exercised

The earlier write-up inferred the blocker from reading validator source and conceded no admission attempt had been made. For this revision I ran three checks on 2026-12-03.

**1. The worker's manifest validator, run on the real ABI.** I extracted `validateProjectConstructor` and its helpers unchanged from `dist/cli.js` of https://github.com/Identity-md/worker at `75b95b7629c6dce78e15e42af39df1f398367834` (still the head of `main`) and called it with the ABI compiled from the trunk:

| Manifest `constructorArgs` | Result |
|---|---|
| `["$owner", <one word>]` | Throws `SeasonRoster: unsupported constructor type address[] at 1` |
| `["$owner", "0x40", "29", <29 addresses>]` (hand-encoded tail, the 32-word maximum) | Throws `SeasonRoster: expected 2 constructor arguments, got 32` |
| Control: a one-`address` constructor with `["$owner"]` | Accepted |

**2. The launch service's import endpoint.** `POST https://api.imd.fun/requests/import` with the trunk commit and `kind: "contracts"` answered `ok: true`, `baseCommit` `346d15a…`, 539 KB. The repository is acceptable as a launch source.

**3. The launch service's free check.** `POST https://api.imd.fun/requests/check` with `launch.open`, `onchain: "evm_contracts"`, `chainId: 8453`, the trunk's `repoUrl` and `baseCommit`, and an objective stating the exact `constructor(address owner, address[] stocks)` with 445 addresses and no wrapper:

| Body | Blockers returned |
|---|---|
| No steps | `audit_required` |
| Steps, no shape | `invalid_input` |
| `audit-imported-code`, `adapt-contract-project`, shape `chain` | `launch_requires_review` |
| The same plus `adversarial-review` | **None.** HTTP 200, `blockers: []` |

The accepted body's plan has ten steps: audit as it arrived; "Adapt them to launch, fixing what the audit found"; tests; "Write what to deploy"; four specialist audits; a judge; "Deploy on Base".

**What this establishes.** The intake does not examine constructor types and would sell this launch. The rejection sits later, in the worker, at "Write what to deploy", where the validator in check 1 runs. IMD's documentation says the same in prose: constructors "take static address, unsigned-integer, bool and bytes32 arguments, `$owner` and `$contract:EarlierName`" (https://imd.fun/docs/llms.txt). So a paid launch of this trunk has two possible outcomes: the adapt step rewrites the constructor into a launchable form, which is not the constructor the goal specifies, or the launch fails at the manifest after the payment is spent.

**What remains untested.** A paid launch. No public endpoint takes a manifest, and I did not spend the requester's allocation to find out which of the two outcomes occurs.

**The judgment I made, stated plainly.** In episode 2 I had a launchable form: a contract with the list compiled in and `constructor(owner)`. In episode 3 I removed it because it departed from the goal's `constructor(owner, stocks)` and I had no requester amendment. I then held both allocations rather than buy a launch whose adapt step would make the same departure without the requester's say. That kept the source faithful to the wording and delivered nothing on chain. Option 1 in section 2 reverses that decision with the requester's consent.

Other launch facts, from `launch-rules/*` and `release-evidence/exact-launch`:

- Base 8453 lists `evm_contracts` in the service's capabilities (confirmed again today).
- `evm_project` would add a token and a pool, which the goal forbids.
- Explorer verification is not automatic. IMD's build attestation is not source verification.
- A site order alone could not name a live roster address, so the website allocation was not spent separately.

## 7. How the work was run

Eight batches, 28 of 50 items used, all 28 accepted, none failed. No child job, ask, watch or mandate was used. In episode 1 five further code waves were refused because the plane runs one wave at a time; later waves carried their pieces.

| Batch | Kind | Items | Each item was asked for | Result had to contain |
|---|---|---|---|---|
| `roster-contract` | code | 1 | The contract, base tests, mocks, deploy script, README as spec | Files, test counts, sizes |
| `base-facts` | research | 2 | Stock-token interface; Base deployment limits | Sourced answers. `stock-token-interface` was source-flagged. |
| `roster-launchable` | code | 8 | `launchable`, `proofs`, `takeover`, `pause`, `endorse`, `weights`, `audit`, `rehearsal`: one area each | Tests or report for that area; a verdict for audit and rehearsal |
| `launch-rules` | research | 2 | Constructor rules; release path | Sources with pinned locations |
| `roster-conformance` | code targets | 3 | Contract repair; site test runner; independent review | Commands run, counts, hashes, findings |
| `release-evidence` | research | 2 | Whether the exact constructor can launch; the token interface at a pinned block | Evidence type per claim. `stock-interface` was source-flagged. |
| `roster-browser` | code targets | 6 | `binding`, `entries`, `history`, `wallet`, `browser`, `audit` | Reviewed revision, files, checks actually run, limits |
| `roster-client-repairs` | code targets | 4 | Wallet canonicality; history coverage; browser layout; handoff review | Same |

The results this report rests on are named where they are used. Trunk revisions by wave: `649eebe` (1), `779ae13` (3), `be1079b` (5), `bb34b60` (7), `346d15a` (8).

## 8. Adoption

As of 2026-12-03 UTC: **0** confirmed independent, self-funded builder claims. No registration, claim or endorsement was made, paid for or staged for the goal; fixture activity in tests counts for nothing. With no live contract, the target of one claim by 2026-12-12 23:59 UTC cannot be met unless a deployment lands first.

## 9. Corrections in this revision

| Reviewer finding | Reproduced? | What changed |
|---|---|---|
| Goal not met, and the blocker was never exercised | Yes | The report now leads with "not met". The blocker is exercised: the validator throws on the real ABI, and the launch service's check is recorded, including that it does **not** block the order (section 6). The embedded close-out block is removed. The deployment itself is still absent. |
| Detail view fails on the shipped endpoints at 445 stocks | Yes, as mass 429s; in my run the view returned 153 of 445 balances rather than rejecting | Recorded as D1 (High, open) with measurements and a tested fix path. "Balances are available" and "release candidate" are withdrawn. |
| History figure of 1,800 calls cannot occur on the primary endpoint | Yes | Table corrected to 12,800 calls and about 51,200 requests per contract; 49-fold corrected to about 7-fold (D2). |
| GOOGLc block number and hash name different blocks | Yes | Correct block is 65,501,741. Both blocks re-read and tabulated (section 4). |
| Stock snapshot is 33 behind and undated | Yes | Date, gap, both digests, the 33 symbols and a 478-stock gas estimate added (section 4). |

## 10. What a completed goal still needs

1. The requester's choice among the three routes in section 2.
2. A fresh stock snapshot taken immediately before construction.
3. A code wave for D1 (batched, hash-pinned reads), and a decision on D2; then R1 and R2.
4. The deployment: address, creation transaction and block, `owner()`, and the `stockTokens()` digest read back at a safe block.
5. Source verification on an explorer for 8453, with its match status.
6. The published site bound to that address, checked once against the real endpoints with a real wallet.
7. A dated count of `Claimed` events from the deployment block, with each claimer's independence and self-funding corroborated or marked unknown.
