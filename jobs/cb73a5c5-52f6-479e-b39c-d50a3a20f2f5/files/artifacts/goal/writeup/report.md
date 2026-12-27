# CASPr Guild Badges (CASPR) on Sepolia

**Live on Sepolia, chain ID 11155111.** [Launch 3932](https://api.imd.fun/launches/9609ac38-9cd9-4f34-a8e4-e27e334f5afc) deployed the test scoreboard and one ERC-721 collection. A collectable becomes a team badge when its holder locks it. Minting costs **0 ETH** plus network gas. The supply cap is **12,000**. At the deployment block, **0** badges had been minted.

| Deployment order | Contract and source | Sepolia address | Client ABI |
|---|---|---|---|
| 1 | [SepoliaMockScoreboardHook](https://github.com/identity-md-launches/launch-3932-deploy-goal-s-two-contracts/blob/1623458e7755379d6fc2f36da598a49046133fba/src/SepoliaMockScoreboardHook.sol) | [`0x93b7ef0aaeee492a947b0ac388da9ebf147bb4b8`](https://sepolia.etherscan.io/address/0x93b7ef0aaeee492a947b0ac388da9ebf147bb4b8) | [Hook JSON](https://github.com/identity-md-launches/launch-3932-deploy-goal-s-two-contracts/blob/1623458e7755379d6fc2f36da598a49046133fba/docs/abi/SepoliaMockScoreboardHook.json) |
| 2 | [GuildCaspr12K](https://github.com/identity-md-launches/launch-3932-deploy-goal-s-two-contracts/blob/1623458e7755379d6fc2f36da598a49046133fba/src/GuildCaspr12K.sol) | [`0x12cf5d9b0474ddc97dd2fb1cfacaf873adf80174`](https://sepolia.etherscan.io/address/0x12cf5d9b0474ddc97dd2fb1cfacaf873adf80174) | [Collection JSON](https://github.com/identity-md-launches/launch-3932-deploy-goal-s-two-contracts/blob/1623458e7755379d6fc2f36da598a49046133fba/docs/abi/GuildCaspr12K.json) |

The [launch review](https://api.imd.fun/jobs/ddea0b2d-afb8-4739-a0fe-3964fc7bb76d/submissions) retained two low findings and one informational finding. All **263 release tests passed**. Three points matter for holders and integrators.

- **Scoring.** The required Sepolia mock lets any wallet qualify for GAME_LEADERS, even with a score of zero.
- **Identity.** The bridge accepts a decentralized identifier (DID) without proof of control. An ordinary transfer releases the claim.
- **Recovery.** A batch leaves the destination authorized to take later badges. Reserve at least one badge for the final `executeBadgeRecovery` call.

## Deployment and source of record

The [completed deployment job](https://api.imd.fun/jobs/ddea0b2d-afb8-4739-a0fe-3964fc7bb76d/result) (`caspr-sepolia`, job `ddea0b2d-afb8-4739-a0fe-3964fc7bb76d`) used the contracts-only `evm_contracts` path. Its [manifest](https://github.com/identity-md-launches/launch-3932-deploy-goal-s-two-contracts/blob/1623458e7755379d6fc2f36da598a49046133fba/launch.json) puts the mock first, then passes its address and the specified authority to `GuildCaspr12K(address scoreboardHook_, address authority_)`. The factory created both in **one zero-value transaction**. The [standalone script](https://github.com/identity-md-launches/launch-3932-deploy-goal-s-two-contracts/blob/1623458e7755379d6fc2f36da598a49046133fba/script/DeploySepolia.s.sol) has the same order and arguments, with a wrong-chain guard in `run()`. The script tests ran locally.

| Deployment check | Verified value |
|---|---|
| Transaction for both contracts | [`0x4563f7a5dc89ac0eeee5262b47fcc7a14dd44b5c2d1536f4f6e893e1a5520a3e`](https://sepolia.etherscan.io/tx/0x4563f7a5dc89ac0eeee5262b47fcc7a14dd44b5c2d1536f4f6e893e1a5520a3e) |
| Status and time | Success (`0x1`), 27 December 2026 at 08:16:00 UTC |
| [Block 12,421,995](https://sepolia.etherscan.io/block/12421995) | `0x6bd8955ae68ba1ca0a8aab7dab2fb47a7481192044145612af091c152f7bdaf3` |
| Immutable `scoreboardHook()` | `0x93b7ef0aaeee492a947b0ac388da9ebf147bb4b8` |
| Immutable `authority()` | `0x293a101C65A367263141E0F354f1c6fCD190CEf3` |

Use the **release** for clients and reproducible builds. The two repositories differ in recovery behavior.

| Revision | Repository | Commit |
|---|---|---|
| Deployed release | [identity-md-launches/launch-3932-deploy-goal-s-two-contracts](https://github.com/identity-md-launches/launch-3932-deploy-goal-s-two-contracts/tree/1623458e7755379d6fc2f36da598a49046133fba) | `1623458e7755379d6fc2f36da598a49046133fba` |
| Reviewed goal trunk | [identity-md-launches/goal-3930-build-test-foundry-unit.git](https://github.com/identity-md-launches/goal-3930-build-test-foundry-unit/tree/920e5f56a58ef726df7b2a537e1d34fc0e7da68d) | `920e5f56a58ef726df7b2a537e1d34fc0e7da68d` |

### What the chain confirms

For this report I repeated the receipt, transaction, `eth_getCode` and immutable getter checks at the deployment block through [PublicNode](https://ethereum-sepolia-rpc.publicnode.com) and [dRPC](https://sepolia.drpc.org). Both agreed. I matched the creation code in transaction order to the [launch attestation](https://api.imd.fun/launches/9609ac38-9cd9-4f34-a8e4-e27e334f5afc). The hook runtime matched its attested hash directly. For the collection, clearing the two immutable address values in a copy of the deployed code reproduced the attested template hash. The goal's episode 5 rebuild also matched both runtimes after inserting the immutable values.

| Contract | Creation bytes | Runtime bytes | Keccak-256 of actual runtime at block 12,421,995 |
|---|---:|---:|---|
| Hook | 327 | 301 | `0x70c3158d5dbc9933712753dd35ce255318453c78c92cecc3ff029e9590b6695a` |
| Collection | 19,508 | 18,533 | `0x30776953d81fb4d3c633f9c96c76609caa11dd60cc058f79bf022b1295422c4d` |

Additional PublicNode reads at that block returned `CASPr Guild Badges`, `CASPR`, cap `3000`, buckets `200` and `9800`, quorum `2` and delay `172800` seconds. All four minted counts, all four locked counts, total supply and both ETH balances were zero. The authority address had no code. `supportsInterface` returned true for ERC-165 (`0x01ffc9a7`), ERC-721 (`0x80ac58cd`), metadata (`0x5b5e139f`), ERC-4906 (`0x49064906`) and ERC-5192 (`0xb45a3c0e`), and false for `0xffffffff`. These are historical reads. No live mint, lock or recovery was sent as a check.

**Source verification succeeded according to the [launch record](https://api.imd.fun/launches/9609ac38-9cd9-4f34-a8e4-e27e334f5afc).** On 27 December 2026 it recorded verification for the [hook](https://sepolia.etherscan.io/address/0x93b7ef0aaeee492a947b0ac388da9ebf147bb4b8#code) at 08:20:13.158 UTC and the [collection](https://sepolia.etherscan.io/address/0x12cf5d9b0474ddc97dd2fb1cfacaf873adf80174#code) at 08:21:04.646 UTC. Both earlier errors cleared. Etherscan returned HTTP 403 to direct page requests, so the verification times come from IMD. The runtime comparisons above used independent RPC reads.

## Using the collection from an EOA

[Section 4 of the public specification](https://pds.ein.place/drop/launch-20261223/game-board-scoring-hook-spec.md) covers the badges. The public file checked for this report has SHA-256 `fb6464ac4337fae57d4c06c31ce35ae1926ceaa39d02779604459e59ec538ec6`. The binding Sepolia parameters require the mock. The [release conformance matrix](https://github.com/identity-md-launches/launch-3932-deploy-goal-s-two-contracts/blob/1623458e7755379d6fc2f36da598a49046133fba/docs/CONFORMANCE.md) records **54 of 55 met**, including all 15 required views. The [trunk matrix](https://github.com/identity-md-launches/goal-3930-build-test-foundry-unit/blob/920e5f56a58ef726df7b2a537e1d34fc0e7da68d/docs/CONFORMANCE.md) recorded **53 of 54**. The launch added a check for batched recovery. The one unmet rule in both is strict top-scorer qualification through a real `MasterScoreboardHook`. The collection checks its immutable hook, which cannot be switched to a real leaderboard. This release covers Deliverable C only.

The [design record](https://github.com/identity-md-launches/launch-3932-deploy-goal-s-two-contracts/blob/1623458e7755379d6fc2f36da598a49046133fba/docs/DESIGN.md) describes the implementation choices where the brief left details open. These include who can mint each cohort, the mock's qualification rule, DID reuse, the shared core denominator, face order, avatar encoding and recovery lists. Calls below go to the collection unless labeled as hook calls. Send zero ETH.

| Cohort | Cap | Call and eligibility |
|---|---:|---|
| 0 · IMD_EXCLUSIVE | 3,000 | Only the immutable authority can call `mintImdExclusive(address to)` for a nonzero recipient. This is its sole special permission. |
| 1 · PROOF_HOUSE | 3,000 | `mintProofHouse()` mints to the caller. Open and repeatable. |
| 2 · GAME_LEADERS | 3,000 | From the same address, call `postMockScore(uint256)` on the hook, then `mintGameLeader()` on the collection. Any score qualifies permanently. The collection reads `isQualifiedTopScorer(msg.sender)` from the hook. The lifetime limit of one mint per address survives transfer and recovery. |
| 3 · ATPROTO_BRIDGE | 3,000 | `mintAtprotoBridge(string did)` mints to the caller with an unused `did:plc:` followed by exactly 24 characters from `a-z` and `2-7`. Only the current holder can rebind with `bindAtDid(uint256,string)`. |

Each mint returns one ID. Unused places cannot move between cohorts. A single wallet can fill cohorts 1 and 3, and one person can qualify multiple addresses for cohort 2. The collection uses `_mint` without checking ERC-721 receiver support. Minting to a contract unable to move the token can strand it permanently. Use a wallet that can control the badge.

**DIDs are unique only while bound.** Rebinding frees the old DID. An ordinary transfer to a different owner clears the binding and makes the DID available to anyone immediately. Even moving between your own EOAs can lose the DID before the receiving wallet rebinds. The same DID can support successive mints after release. Self-transfers and recovery preserve the binding. Check the DID document and current `ownerOf` independently before relying on identity.

### Transfers, locks and weight

- **UNLOCKED (0)** is the mint state. Standard ERC-721 transfers and approvals work. Active weight is zero.
- **HOLDER_BADGE (1)** starts with the owner's `lockAsBadge(tokenId)`. The owner can call `unlockFromBadge(tokenId)` at any time without a fee, gate or delay.
- **EXTERNAL_LOCKED (2)** starts with `lockToExternalBadge(tokenId, anchor)`. The anchor must have code. Owner-only `unlockFromExternalBadge(tokenId)` requires `IExternalBadgeAnchor.canUnlock(collection, tokenId, caller)` to return true. **A broken or refusing anchor can lock the badge permanently.** No override exists.

Both locked states block ordinary transfers, activate weight and emit ERC-5192 `Locked`. Unlock emits `Unlocked`. Unlock before changing lock type. Approvals can persist through locking or be given while locked. Review token and operator approvals before unlocking. Only the owner can change locks, DIDs or labels.

`activeWeightWad` uses `1e18` for 100%. Each locked cohort 0 badge gets `floor(2e16 / lockedIMD)` from the fixed 200 bps bucket. Each locked badge in cohorts 1–3 gets `floor(98e16 / lockedCore)` from the 9,800 bps bucket, where `lockedCore` sums all three locked counts. Two locked IMD badges therefore get 1% each regardless of the core count. Empty buckets contribute zero. Any remainder from rounding stays unassigned. Read all weights at one block.

The [contracts-only manifest](https://github.com/identity-md-launches/launch-3932-deploy-goal-s-two-contracts/blob/1623458e7755379d6fc2f36da598a49046133fba/launch.json), ABIs and reviews show no ERC-20, liquidity pool, pooled payment path, Safe, proxy, collection administrator, pause, burn or upgrade mechanism. The factory retains no power. Neither contract has a payable entry point or withdrawal function. ETH forced into a contract would be stranded.

## Recovering badges without leaving authorization open

The [deployed recovery code](https://github.com/identity-md-launches/launch-3932-deploy-goal-s-two-contracts/blob/1623458e7755379d6fc2f36da598a49046133fba/src/GuildCaspr12K.sol#L255-L333) works per wallet. The destination chooses which IDs to recover. Neither the authority nor an individual guardian can bypass the quorum.

1. **Choose guardians.** The holder calls `setGuardians(address[3])` with three distinct nonzero addresses other than the holder. The three can be replaced as a set. There is no removal-only call. Check `guardiansOf(wallet)` and `epoch(wallet)`.
2. **Agree on a destination.** Two guardians independently call `initiateOrApproveRecovery(wallet, newWallet)` for the same nonzero address, different from the original wallet. The second matching vote schedules recovery for two days later and consumes all standing votes. A change of destination requires two fresh votes and a fresh delay. Repeating the scheduled destination cannot restart its timer.
3. **Check both wallets.** Read `recoveryOf(wallet)` for the approved address and `readyAt`, and check for any standing recovery on the destination itself. Only the approved destination can execute, starting exactly at `readyAt`. The original wallet can call `cancelRecovery()` while a vote or schedule stands, even after maturity or between batches.
4. **Move a nonempty list of distinct IDs still owned by the original wallet.** One bad ID reverts that list. If the entire list fits, use `executeBadgeRecovery(wallet, tokenIds)` once. For a larger holding, use `executeBadgeRecoveryBatch(wallet, tokenIds)` only for intermediate lists. Finish with **`executeBadgeRecovery` on the last nonempty list**. Confirm the original wallet's epoch increased and `recoveryOf` cleared. Any omitted badges then require a new quorum and delay.

For example, the release tests moved 3,000 badges using two intermediate lists of 1,000 and a final list of 1,000. Estimate gas for each list. The [audit judge](https://api.imd.fun/jobs/ddea0b2d-afb8-4739-a0fe-3964fc7bb76d/submissions) reported about 11,000 gas per unapproved badge and 14,000 with a token approval in local tests. The suggested 1,000 is a planning estimate. The contract enforces no fixed list cap.

**Why the final call matters.** The [launch adaptation](https://github.com/identity-md-launches/launch-3932-deploy-goal-s-two-contracts/blob/1623458e7755379d6fc2f36da598a49046133fba/ADAPTATION.md) added the batch path for large holdings. It leaves the epoch and authorization unchanged, with no expiry. The approved destination can keep taking later arrivals without another quorum or wait. If batches empty the wallet, the destination cannot close the schedule with an empty list. It needs another badge in the old wallet for a final call, or the old wallet must cancel or replace its guardians. A lost key may rule out the latter options. This broader authorization was an implementation decision made during launch.

Setting guardians, cancelling or completing the final execution increments the original wallet's epoch and invalidates prior recorded votes. Pending approvals mined after that change can count in the new epoch if the senders remain guardians. Watch `RecoveryScheduled` and recheck after cancellation. A new quorum still starts a full two days. Two colluding guardians can transfer control if the holder does not cancel. A compromised original key can also obstruct recovery by cancelling.

Recovery clears token approvals and preserves the cohort, face, lock state, anchor, locked counts, weight, label and DID. It can change ownership without asking the anchor, while the badge stays locked to it. A hostile destination can retain a DID indefinitely. If the destination already has a mature recovery, its approved successor can take an incoming badge immediately.

## Artwork and read interface

Each `tokenURI` contains base64 JSON with one embedded base64 SVG hexagon. IDs start at 1 across the collection. The immutable face index is `(tokenId - 1) % 9`, so mint order determines the face. Other mints can influence it. There is no random draw or face-based weight.

**Exact geometry.** I matched the [published CASPr.shape.json](https://pds.ein.place/drop/monotile-scaffold/assets/CASPr.shape.json) to the [release fixture](https://github.com/identity-md-launches/launch-3932-deploy-goal-s-two-contracts/blob/1623458e7755379d6fc2f36da598a49046133fba/test/fixtures/CASPr.shape.json) and decoded the nine packed constants in [CasprFaces.sol](https://github.com/identity-md-launches/launch-3932-deploy-goal-s-two-contracts/blob/1623458e7755379d6fc2f36da598a49046133fba/src/lib/CasprFaces.sol). All **54 vertices × 4 signed integers = 216 integers** matched the source `points` in order. The file's SHA-256 is `39255b810b98a6aeeefaf98e51615009606ddd8eaf4fb006da6aa4370b0d38c6`. Each SVG preserves its six exact tuples in `data-tuples`, over the basis `(1, ξ, √15, ξ√15)` with ξ at π/3.

**Display precision.** The SVG `points` attribute uses an integer screen projection at 1,000 units per lattice unit with the y-axis inverted. For tuple `(a,b,c,d)`, the renderer rounds `x = 500 × (2a + b + (2c + d)√15)` and `y = -500 × (b√3 + d√45)` to the nearest integer, ties away from zero. All 108 projected coordinates agreed with an 80-digit calculation. The maximum absolute error per coordinate was under 0.492 SVG units. Use `data-tuples` to recover exact geometry.

| Index and face | Trunk, populated | Release, populated | Trunk, independent cold sample max |
|---|---:|---:|---:|
| 0 Gamma | 217,392 | 217,414 | 217,834 |
| 1 Delta | 217,602 | 217,624 | 218,044 |
| 2 Theta | 217,955 | 217,977 | 218,397 |
| 3 Lambda | 217,621 | 217,643 | 218,063 |
| 4 Xi | 217,547 | 217,569 | 217,983 |
| 5 Pi | 217,003 | 217,025 | 217,445 |
| 6 Sigma | 218,708 | **218,730** | **219,144** |
| 7 Phi | 217,283 | 217,305 | 217,731 |
| 8 Psi | 217,339 | 217,361 | 217,786 |

The first two gas columns show `tokenURI` calls with a DID, full label and external lock from `p2-build/conformance` and [release conformance](https://github.com/identity-md-launches/launch-3932-deploy-goal-s-two-contracts/blob/1623458e7755379d6fc2f36da598a49046133fba/docs/CONFORMANCE.md#measured-tokenuri-gas). The release measured 27 calls across three configurations, with possibly warm storage. The third column comes from `x3-probe/shape-uri`, which decoded 108 trunk URIs at IDs 10,000–10,008 across lock, DID and label combinations. All samples were below **16,770,000 gas**. These local measurements exclude caller overhead and do not establish a universal maximum.

### Wallet and indexer reference

I checked all 15 section 4 views in the [release ABI](https://github.com/identity-md-launches/launch-3932-deploy-goal-s-two-contracts/blob/1623458e7755379d6fc2f36da598a49046133fba/docs/abi/GuildCaspr12K.json). Cohort and lock enums use `uint8`. In this table `id` means `uint256` and `c` means `uint8` from 0 through 3.

| Read | Methods |
|---|---|
| Bounds and supply | `COHORT_CAP()`, `IMD_BUCKET_BPS()`, `CORE_BUCKET_BPS()`, `totalSupply()` |
| Counts | `cohortMinted(c)`, `cohortLockedCount(c)` |
| Badge | `ownerOf(id)`, `cohortOf(id)`, `casprFaceOf(id)`, `lockStateOf(id)`, `locked(id)`, `activeWeightWad(id)` |
| Identity and composition | `atDidOf(id)`, `tileLabelOf(id)`, `stackedAvatarHash(uint256[])` |

The owner can call `setSwornTileLabel(id, bytes32 labelHash)` while locked or unlocked. Zero clears the label. The stack hash is `keccak256(abi.encode(tokenIds, faces, labels))` over ordered `uint256[]`, `uint8[]` and `bytes32[]` arrays. Repeats are allowed. Empty stacks and nonexistent IDs revert. Index ownership from `Transfer`, mint details from `BadgeMinted`, lock changes from `Locked` and `Unlocked`, and refresh the affected token on ERC-4906 `MetadataUpdate` for lock, DID or label changes. Recompute weights from counts because locking one badge changes other badges' shares.

## Tests and independent review

All 19 goal items settled, including 14 accepted build targets with 14 successful independent checks. The test counts below come from the contributors' runs and overlap across revisions. My checks for this report used the public source, release records and read-only RPC calls.

### Deployed release

The [accepted launch submissions](https://api.imd.fun/jobs/ddea0b2d-afb8-4739-a0fe-3964fc7bb76d/submissions) trace the changes from the reviewed trunk to the [release tests](https://github.com/identity-md-launches/launch-3932-deploy-goal-s-two-contracts/tree/1623458e7755379d6fc2f36da598a49046133fba/test). All nine launch stages were accepted and [all seven admission checks](https://api.imd.fun/launches/9609ac38-9cd9-4f34-a8e4-e27e334f5afc) passed, including independent review, bytecode, manifest and protected invariants.

| Stage | Evidence and outcome |
|---|---|
| `audit_imported_code` | Re-ran 230 tests. AUD-1 (low) found a 3,000-ID recovery needed about 33.2 million gas in simulation. The old single execution consumed the quorum even for a partial list. AUD-2 (informational) found that the floating compiler changed the bytecode. |
| `adapt_contract_project` and `manifest` | Added the batch path and `RecoveryBatchExecuted`, pinned Solidity 0.8.26 in all seven source files and updated the ABI. Added [16 audit regressions](https://github.com/identity-md-launches/launch-3932-deploy-goal-s-two-contracts/blob/1623458e7755379d6fc2f36da598a49046133fba/test/regress/AuditRegress.t.sol), six [factory rehearsal tests](https://github.com/identity-md-launches/launch-3932-deploy-goal-s-two-contracts/blob/1623458e7755379d6fc2f36da598a49046133fba/test/deploy/LaunchRehearsal.t.sol) and a batch action to the invariant handler. **252 passed**. The manifest rehearsal checked both immutable getters. |
| `write_foundry_tests` | Eleven more tests covered deployment order, ETH rejection, authority limits, recovery, wallet gas and [custody invariants](https://github.com/identity-md-launches/launch-3932-deploy-goal-s-two-contracts/blob/1623458e7755379d6fc2f36da598a49046133fba/test/invariant/BadgeCustody.t.sol). **263 passed**. The extended invariant run passed 32,768 randomized calls. |
| `audit_flow`, `audit_math`, `audit_permissions`, `audit_economics` | Reviewed the 21 state-changing entry points. The permission tests detected all 30 deliberately weakened guards. Math checked every nonempty bucket denominator. A separate 14,400-call campaign covered DID rebinding, receiver callbacks and both recovery methods, extending the original handler's coverage. |
| `audit_judge` | **266 passed, 0 failed, 0 skipped** including three temporary reproduction tests. The committed suite accounts for **263**. The judge retained two low findings (continuing batch authority and DID capture/reuse) and one informational finding (higher recovery gas with approvals). No blocking finding remained. |

The judge's findings qualify two points in the [release documentation](https://github.com/identity-md-launches/launch-3932-deploy-goal-s-two-contracts/blob/1623458e7755379d6fc2f36da598a49046133fba/README.md). A DID can be reused after it is freed. Batch execution lets the destination collect badges the original wallet never held simultaneously. The holder instructions above account for both.

### Goal trunk before the launch changes

| Landed result | Coverage |
|---|---|
| `w1-foundation/foundation` | 13 initial tests. Supplied the fixture, face library, interfaces and mock, plus vendored forge-std v1.18.0 and OpenZeppelin Contracts v5.7.0. |
| `p2-build/guild` | Collection and 49 unit tests. The hardened trunk measured 18,324 runtime bytes and 19,299 creation bytes, before the launch batch function. |
| `p2-build/t-mint` | 14 tests, including all 12,000 mints and rejection of mint 3,001 in each cohort on one local deployment. Also covered caller restrictions, transfer behavior, interfaces and DIDs. |
| `p2-build/t-lock` | 61 tests across both lock types, six anchor mocks, transfer and approval paths, counts, rounding, labels and avatar composition. |
| `p2-build/t-recovery` | 38 tests including guardian validation, conflicting votes, cancellation, the second before readiness and the exact boundary, epoch changes and atomic lists with mixed locks. |
| `p2-build/t-uri` | 17 tests decoding nested metadata for 36 badges across all faces, cohorts, three states and unlocks. Compared exact tuples with the fixture and checked metadata events. |
| `p2-build/t-fuzz` | 17 tests in the fuzz directory covering caps, weights, counts, DID syntax, recovery timing and avatar hashing. They caught 9 of 9 deliberately injected changes. |
| `p2-build/t-invariant` | An independent state model checked supply, ownership, locks, anchors, weights, epochs and ETH across 11 actions, 64 runs × depth 64 = 4,096 calls with zero handler reverts or discards. A separate test filled every cohort. |
| `p2-build/deploy` | Four tests covered the wrong-chain revert, constructor wiring and empty supply, mock qualification and the authority-only mint. |
| `p2-build/harden` and `p2-build/conformance` | **230 passed, 0 failed, 0 skipped in 21 suites**. The goal also recorded a full trunk pass at seed `20261227`. |

**Review and fixes.** `p2-build/r-powers` reported [eight findings](https://github.com/identity-md-launches/goal-3930-build-test-foundry-unit/blob/920e5f56a58ef726df7b2a537e1d34fc0e7da68d/docs/review/powers.md), two medium, five low and one informational. `p2-build/harden` reproduced them and recorded [nine dispositions](https://github.com/identity-md-launches/goal-3930-build-test-foundry-unit/blob/920e5f56a58ef726df7b2a537e1d34fc0e7da68d/docs/review/RESOLUTION.md), splitting POW-2 into two cases. It fixed stale guardian votes (POW-1) and cleared DIDs on ordinary changes of owner (POW-2 transfer). Six of 15 regression tests failed against the old source and passed after correction. The medium concern about DID squatting remained a documented design risk. POW-3 through POW-8 cover open mint concentration, mock qualification, recovery of external locks, late votes, nonexpiring schedules and replacement-only guardians.

`p2-build/r-weights-uri` checked [rounding, views, interfaces and all 54 tuples](https://github.com/identity-md-launches/goal-3930-build-test-foundry-unit/blob/920e5f56a58ef726df7b2a537e1d34fc0e7da68d/docs/review/weights-uri.md) without a finding. `p2-build/r-locks` supplied [functional coverage](https://github.com/identity-md-launches/goal-3930-build-test-foundry-unit/blob/920e5f56a58ef726df7b2a537e1d34fc0e7da68d/docs/review/locks.md) only. `p2-build/r-final` returned **pass** in the [second independent review](https://github.com/identity-md-launches/goal-3930-build-test-foundry-unit/blob/920e5f56a58ef726df7b2a537e1d34fc0e7da68d/docs/review/final.md), confirming all nine dispositions. It recorded 230 passes per run at seeds `271828` and `3141592653`, each with `--fuzz-runs 2000`. That review examined `04f6f48`. The goal recorded no further source, script, dependency or test changes before trunk `920e5f5`. Conformance then corrected the stale README noted in FIN-3.

**Additional independent probes.** Each read-only `x3-probe` item reviewed trunk `920e5f5`, reran the 230-test suite with zero failures or skips and returned pass. These temporary probes exercised the code before the batch addition.

- `x3-probe/locks` exercised hostile anchors, receiver callbacks, full-cap weights and a separate 256 × 128 invariant run. It found no ordinary transfer path for locked badges. An anchor that fails or exhausts gas can prevent unlocking.
- `x3-probe/recovery` ran 35 checks, including 512 sequences of 80 steps against a model. It confirmed DID retention (RC-2 / FIN-1), votes mined after epoch changes (RC-3 / FIN-2) and later arrivals covered by mature schedules (RC-4). RC-1's theoretical timestamp wrap requires being within two days of the `uint64` time limit.
- `x3-probe/mint-powers` ran 22 checks and found no additional admin power. MP-1 records the missing mint receiver check. MP-2 records gas variation across simulated EVM schedules. The probe also confirmed forced ETH stays stranded.
- `x3-probe/shape-uri` checked the 216 integers, 2,592 SVG integer comparisons, 108 decoded URIs and per-face gas. It reported no finding.

### Reproducing the release checks

From the [release checkout](https://github.com/identity-md-launches/launch-3932-deploy-goal-s-two-contracts/tree/1623458e7755379d6fc2f36da598a49046133fba) at the commit above, use Forge 1.9.0 with solc 0.8.26 available locally. The build targets Cancun, uses the IR pipeline and optimizer with 200 runs, and sets `bytecode_hash = "none"`. The dependencies and fixture are in the repository.

```sh
forge fmt --check
forge build --offline --sizes --skip test --skip script
forge test --offline
forge test --offline --match-test test_EachFaceUnderTheGasBound -vvvv
```

The historical wiring can be read without a signer from an archive-capable Sepolia endpoint.

```sh
guild=0x12cf5d9b0474ddc97dd2fb1cfacaf873adf80174
rpc=https://ethereum-sepolia-rpc.publicnode.com
cast call "$guild" 'scoreboardHook()(address)' --block 12421995 --rpc-url "$rpc"
cast call "$guild" 'authority()(address)' --block 12421995 --rpc-url "$rpc"
cast call "$guild" 'totalSupply()(uint256)' --block 12421995 --rpc-url "$rpc"
```

The goal's local probes did not include a Sepolia fork or real delegated-wallet anchors. The trunk final review did not run a static analyzer. Launch reviewers assessed supplied static-analysis warnings, including the zero-initialized vote counter and the intended timestamp comparisons. The live checks covered deployment and read-only state. The mock and self-asserted DID model leave competitive rank and identity control unproven.
