**P$T / PLACE — deliverable and revision evidence. The release is partial; launch acceptance is not met.**

The landed work provides a deployed Sepolia ERC-721, public contract and frontend repositories, a working repository copy of the tree generator, and tested NFT claim/metadata/payment behavior. It does not provide the specified two-pool distribution, embedded smart wallets or automatic mesh activation. The named site still includes external trading integrations and lacks five downloadable generator dependencies. All four reopened release findings reproduce and remain open.

This assignment delivers the requested report and the expressly requested revision-response JSON. It makes no deployment or publication change. A local example, successful existing test suite, or rewritten report cannot establish that an immutable contract or a hosted snapshot was repaired. No synthetic replacement deployment, roster, founder, treasury, binding service or receipt is presented as real. The missing inputs and release work are documented below; the useful deliverable is submitted without a needs-input blocker.

Fresh evidence is from public-source retrievals beginning 2026-12-23T16:47:45.132606+00:00, RPC reads at 2026-12-23T16:49:15.411Z, and hosted-asset checks through 2026-12-23T16:49:21.531968+00:00. Times are UTC. The fetched [product spec](https://pds.ein.place/drop/launch-20261223/pst-spec.md) is 13,855 bytes, SHA-256 `a0607458ed1f03e0653948b986624c21a52ef2e5eff162f7ca694e31e9497cd8`, matching the reviewer’s cited revision. The [context page](https://pds.ein.place/drop/launch-20261223/) returned HTTP 200, SHA-256 `31d62abc9cbcc24faa459305faa93f05e88f22dd68f5bff86fa63ea8de40452e`. The earlier component reports used spec SHA-256 `e0aeaf00eaab1a598056bc8fe3a53d4d377c80601a4a6d4d82a9c83067e540d8`; their single-pool proposals do not establish conformity to the later section 7. The web reader could not access these URLs; browser-user-agent curl retrieved them successfully.

The repository releases are [contracts at 6a4a03d5de636412c7f1325fc2f14f8009bb6a9b](https://github.com/identity-md-launches/launch-3847-workflow-contract-stage-context/tree/6a4a03d5de636412c7f1325fc2f14f8009bb6a9b) and [claim site at 140f6324885b426d263b1809e912cb5d5fb6c218](https://github.com/identity-md-launches/launch-3849-workflow-frontend-stage-context/tree/140f6324885b426d263b1809e912cb5d5fb6c218). Fresh `git ls-remote` reads returned these same revisions for HEAD, main and identitymd/result in each repository. The goal’s `trunk` is `null`: no goal-owned code-wave repository or trunk commit was handed over. These two child repositories hold the code.

The [contracts job result](https://api.imd.fun/jobs/bb6d2493-b71b-457f-b56b-59c96be88281/result) and [frontend job result](https://api.imd.fun/jobs/2cab6815-7ce9-445c-ac7e-ac74a0168ab6/result) report completed repository deliveries at those commits. The [workflow](https://api.imd.fun/workflows/d9b5b8ec-788d-4f4b-bfe4-9bf2a9092922) remains `validating`, `waitingForHosting: true`, updated `2026-12-23T16:48:08.273Z`. Attempt 8 passed deployment configuration and failed static assets at `2026-12-23T16:48:07.671Z` with “The validation endpoint returned HTTP 404.” Completion of the individual jobs is not completion of hosting validation.

The [named site](https://pt-2cab6815.identitymd.eth.limo/) is `pt-2cab6815.identitymd.eth`; the workflow records CID `bafybeihdnxwcbojcr4tfgjprcxeaixsxcvdmifa74oclkvd4vr65ld6xju`. The report checked the named HTTPS origin, not every IPFS gateway. The [hosted deployment manifest](https://pt-2cab6815.identitymd.eth.limo/imd-deployment.json) has SHA-256 `a8e571ff98e16b90af7caea95c40c1afae40091ea0140dbbfa7bf7a78f74476a` and agrees with the committed export. Source and export paths below are links to the pinned public revisions; the evidence relied on is retained in this report because the supplied batch-input files are not part of this delivery.

Chain reads used the [Sepolia PublicNode RPC](https://ethereum-sepolia-rpc.publicnode.com), with state calls pinned to block 12397451. The deployment receipt is confirmed by a fresh JSON-RPC `eth_getTransactionReceipt` read and the release’s [receipt document](https://github.com/identity-md-launches/launch-3849-workflow-frontend-stage-context/blob/140f6324885b426d263b1809e912cb5d5fb6c218/docs/deployment-receipt.md). Sepolia is the only chain evidenced for this release. No additional chain or undisclosed earlier deployment has been certified.

| Receipt field | Verified value |
| --- | --- |
| Chain | Sepolia, 11155111 |
| Collection, symbol PLACE | `0x14ba4c6160eab31035cc7141cb2ef9ce822027bf` |
| Separate LaunchToken ERC-20, symbol P$T | `0x6232383d32ecdac6e9761175c88756237660c6e8` |
| Transaction, covering both creations | [0x9a42434013e9b42abb15dbf5620ea2a0cad53610d4b06359cd88558f5a2327d1](https://sepolia.etherscan.io/tx/0x9a42434013e9b42abb15dbf5620ea2a0cad53610d4b06359cd88558f5a2327d1) |
| Status / block | success (`1`) / 12396903 |
| Deployment block hash | `0x26c63b712d45004f3a1d2beb8cf8dd07dc252067f31d2e92392f69887e26bb46` |
| Deployment time from receipt log timestamp | 2026-12-23T14:50:36+00:00 |
| Sending wallet | `0xcecc29b037f5064fcdf45a5c318f132ef76aa551` |
| Called factory | `0x84cf2bc1dc2af577dba5d62e26f90d041ca38f7a` |
| Outer receipt contractAddress | `null`; creation occurred inside the factory transaction |
| PLACE constructor treasury | `0x293a101c65a367263141e0f354f1c6fcd190cef3` |
| PLACE constructor Merkle root | `0x994fd80a624ff4d46c9f1ef16a202ca22b935a087f9ec448b405507c4588efdc` |
| Fresh observation block | 12397451 |
| Fresh observation block hash | `0xa50c3d1f4744d5146c542ebfac996d01f4660691ad55091af9276537cf1f4355` |
| PLACE runtime | 7,445 bytes; Keccak-256 `0x38fa234fe4188bc8179e907d61cc442bce8138eeb72484bcbd42e5215c1cf3d9` |

The collection’s ERC-2309 event records IDs 1–3000 created into collection custody. Receipt logs and factory events corroborate the two contract addresses. The fresh build matches all 7,445 runtime bytes after inserting only the fetched treasury and root into the compiler’s immutable references. The constructor accepts `(address treasury_, bytes32 merkleRoot_)`; the ABI is published in [the contract repository](https://github.com/identity-md-launches/launch-3847-workflow-contract-stage-context/blob/6a4a03d5de636412c7f1325fc2f14f8009bb6a9b/docs/abi/PersonalSuperpositionToken.json) and [the site](https://pt-2cab6815.identitymd.eth.limo/abi/PersonalSuperpositionToken.json).

These are observed public addresses, not proof of requester designation. The workflow selected its owner as treasury and sole claimant; the supplied requester notes contain no explicit deployer/treasury designation. The difference between sender, factory and treasury does not itself prove fabrication, but requester-supplied-address acceptance remains unverified. The extra ERC-20 and its liquidity deployment do not deliver the specified wallet or mesh functionality. The PLACE root above must not be confused with the separate ERC-20 distributor’s root.

The five build items and the accompanying acceptance conditions have the following status. “Pass” is limited to the stated behavior and evidence; it does not override the failed product requirements.

| Requirement | Status | Delivered behavior and limitation |
| --- | --- | --- |
| 1. ERC-721, 3,000 pre-mined places, symbol PLACE, required metadata fields | Partial | IDs 1–3000 exist and the four fields are rendered on chain. Metadata is generated, not verified canonical house data; founder allocation is absent. |
| 2. Address-only, single-hash Merkle claims; sorted pairs; no admin or upgrade | Partial | Hashing, caller binding and replay prevention pass. Only one leaf and one pool exist; the required two 1,470-place pools and 60 founder places are absent. |
| 3. Exact 2% tithe, treasury payout, exempt claim | Partial | All three transfers collect floor(attached wei / 50) and send the remainder to the prior holder. Claim is nonpayable and exempt. The selected value basis and royalty stacking lack requester confirmation. |
| 4. Connect → verify → claim → metadata → returned content hash | Partial | Source and previously executed browser/fork tests establish the NFT flow. Smart-wallet creation and automatic mesh resolution are absent; no public claim was broadcast in this revision. |
| 5. ERC-4906 and ERC-2981, 200 bps | Pass for implemented NFT | Claim emits MetadataUpdate; royaltyInfo returns treasury and floor(salePrice / 50). No metadata setter or batch update path exists. |
| Claim valid/invalid/replay, tithe and royalty tests, with output | Pass for existing implementation | Fresh 83 Forge tests and five Node tests pass; output is included below. These suites do not test a completed two-pool/wallet/mesh product. |
| Sepolia first; per-chain deployment receipt | Documented Sepolia stage | One successful Sepolia transaction and both resulting token addresses are recorded above. No other chain release is evidenced. |
| No collection admin, proxy or upgrade | Pass for the collection | Source, ABI, runtime match and surface tests support this. It also prevents repairing the current root/allocation in place. |
| Requester-supplied deployer and treasury | Unverified | Actual addresses are known; their explicit designation for these roles is not evidenced. |
| No third-party systems | Fail | Hosted TradePanel activates Uniswap/Permit2-related reads and supports trading. |
| Publish Merkle root and runnable generator | Repository pass; hosted delivery fail | Both repository copies regenerate the exact published tree. Five hosted dependencies remain unavailable. |
| Product spec §§1b, 1c, 4 and 7 | Fail | Token-bound wallet/DID/mesh activation and the required distribution are not implemented. |

The allocation finding `16d346548b209eae4b313e6cd8fa3aaaa0b1cfcbd094e6aa258ce744142c1a11` is reproduced. At block 12397451, `totalSupply()` and `balanceOf(collection)` both decode to 3000; `claimedCount()` is 0; `ownerOf(1)` and `ownerOf(3000)` are the collection; `balanceOf(0x293a101c65a367263141e0f354f1c6fcd190cef3)` is 0. `ownerOf(0)` and `ownerOf(3001)` revert with `InvalidTokenId`. No founder recipient has been supplied, and the constructor event shows no direct founder allocation to any recipient.

A read-only `eth_call` of `claim([])` from the sole listed address returns token ID 1. The same call from a generated test-only outsider address returns `InvalidProof` (`0x09bde339`). This did not submit a transaction or alter ownership. The published tree contains exactly one proof entry, `[]`; independently hashing the member’s packed 20 bytes produces the current immutable root. The source permanently records a claim per caller, including after transfer. Only one place can leave this inventory through the implemented claim path; the other 2,999 have no release path under this configuration.

Section 7 requires independent individual and organisation pools of 1,470 places each and 60 direct founder mints. The contract has one root, one counter, one claim path and no founder mint. Direct calls to `individualRoot()` and `organisationRoot()` revert with empty data. Neither their ABI entries nor the proposed group-claim selectors appear in the published ABI or parsed runtime PUSH4 constants. This absence is corroborated by the full matched source, not treated as proof based on string search alone. Sources: [collection source](https://github.com/identity-md-launches/launch-3847-workflow-contract-stage-context/blob/6a4a03d5de636412c7f1325fc2f14f8009bb6a9b/src/PersonalSuperpositionToken.sol), [published tree](https://github.com/identity-md-launches/launch-3847-workflow-contract-stage-context/blob/6a4a03d5de636412c7f1325fc2f14f8009bb6a9b/data/tree.json), [spec §7](https://pds.ein.place/drop/launch-20261223/pst-spec.md); historical checks b03-a/b, b04-a/b and b07-objective/spec.

The cause remains in the immutable release. Closing this finding requires approved claimant rosters for both pools, a designated founder recipient, and a corrected Sepolia deployment with two roots, separate counters/claim paths, pool isolation and founder mint receipts. Replacing only a JSON allowlist or frontend cannot change the current root.

The wallet/mesh finding `c9aefb9649f48f077c45cc4a369797582b3d6d12f3f5e61b1d6d31cda5671260` is reproduced. The matched collection source has no token-bound account creation, ERC-1271 signature implementation, public DID or binding descriptor, transition history or first-party activation call. Direct `house()` and `binding(1)` calls revert with empty data. Their selectors and `isValidSignature(bytes32,bytes)` are absent from this collection’s ABI/runtime dispatcher. The public manifest names only LaunchToken and PersonalSuperpositionToken; the inspected frontend has no wallet or einmesh integration. The live metadata is exactly:

```json
{"name":"Place 1","tile":"aperiodic-01","words":["arc","arc","arc"],"$PLACE":1,"bound_key":null}
```

Its decoded UTF-8 bytes hash to `0x70b1815b221aa35ba9bfd04fc75742b690355aa3b58c9df7d2a0179079b4165c`, equal to live `contentHash(1)`. It contains no account, supported AT DID or mesh route. `bound_key` becomes the first claimant address after a claim and remains that historical address after NFT transfer; it does not create an account or establish an active network place. Sources: [renderer](https://github.com/identity-md-launches/launch-3847-workflow-contract-stage-context/blob/6a4a03d5de636412c7f1325fc2f14f8009bb6a9b/src/PlaceMetadata.sol), [claim/metadata client](https://github.com/identity-md-launches/launch-3849-workflow-frontend-stage-context/blob/140f6324885b426d263b1809e912cb5d5fb6c218/web/src/place.ts), [manifest](https://pt-2cab6815.identitymd.eth.limo/imd-deployment.json); b06-flow and b07-spec.

The defect therefore remains in the released product. Closing it needs real wallet/account implementation and deployment, the full binding descriptor and authenticated transition behavior, canonical tile/DID/route records, and first-party activation/resolution evidence. Owner-authorized signing, replay/expiry, transfer/session invalidation, recovery and ownership-cycle cases need tests against that implementation, including the founder allocation. A mock directory or invented route is not evidence that the mesh serves a claimed tile. No such replacement or activation is delivered here.

The hosted trading finding `6395a1e2acedc065988b85aba8496ca9595cf92701e486fd66979ca1684785d8` is reproduced. The downloaded [active JavaScript bundle](https://pt-2cab6815.identitymd.eth.limo/assets/index-CEwAuIkk.js) has SHA-256 `2bae4bd6d210a6aa88f9222f77c6d199865798643c51a8b86a7e61028e31b56b`, identical to the committed export. It contains `getSlot0` twice, `universalRouter` twice, `permit2` twice and `stateView` once. The source establishes reachability: [App.tsx:104](https://github.com/identity-md-launches/launch-3849-workflow-frontend-stage-context/blob/140f6324885b426d263b1809e912cb5d5fb6c218/web/src/App.tsx) mounts TradePanel, [TradePanel.tsx:45](https://github.com/identity-md-launches/launch-3849-workflow-frontend-stage-context/blob/140f6324885b426d263b1809e912cb5d5fb6c218/web/src/components/TradePanel.tsx) invokes usePool, and [data.ts:67](https://github.com/identity-md-launches/launch-3849-workflow-frontend-stage-context/blob/140f6324885b426d263b1809e912cb5d5fb6c218/web/src/data.ts) enables the pool query once the wallet is ready. This query reads pool state, token/Permit2 allowances and router code before a trade is entered.

The manifest configures StateView `0xe1dd9c3fa50edb962e442f60dfbc432e24537e4c`, Permit2 `0x000000000022d473030f116ddee9f6b43ac78ba3` and Universal Router `0x3a9d48ab9751398bbfa63ad67599bb04e4bdf98b`. Existing browser evidence b05-export observed these reads through the injected wallet. This revision confirms the same bundle and reachable code; it did not send a swap or repeat the browser exercise. Same-origin asset requests do not eliminate external on-chain integrations. b05-export also demonstrated that an unrestricted wallet-announced icon can trigger an outside image request. Conversely, library documentation URLs and unused ENS/IPFS helpers alone are not evidence of active requests.

A release fix requires rebuilding and publishing the claim client without TradePanel, its pool/allowance queries, swap/Permit2 code and the unnecessary LaunchToken ABI/configuration. It must use the final collection ABI, keep required assets local, constrain wallet-icon loading, and be exercised at its final URL with recorded wallet calls and page requests. The current published site has not been changed.

The hosted generator finding `60d8bead3639c78883c56715f22525a4bec29927ed2efb9bf45c744cae89fe85` is reproduced. All 19 manifest assets exist and match their declared hashes in the pinned repository export. At the named origin, 14 of 19 return matching bytes. The five failures were each fetched three times, two seconds between attempts, using curl with a browser user agent:

| Hosted path under `https://pt-2cab6815.identitymd.eth.limo/` | Three HTTP results | Final observation (UTC) |
| --- | --- | --- |
| `tools/vendor/noble-hashes/LICENSE` | 404 / 404 / 404 | 2026-12-23T16:49:20.870576+00:00 |
| `tools/vendor/noble-hashes/_u64.js` | 404 / 404 / 404 | 2026-12-23T16:49:20.860446+00:00 |
| `tools/vendor/noble-hashes/package.json` | 502 / 502 / 502 | 2026-12-23T16:49:21.531968+00:00 |
| `tools/vendor/noble-hashes/sha3.js` | 404 / 404 / 404 | 2026-12-23T16:49:20.892430+00:00 |
| `tools/vendor/noble-hashes/utils.js` | 404 / 404 / 404 | 2026-12-23T16:49:21.044630+00:00 |

The downloaded tree module imports the missing `sha3.js`; a site-only download is incomplete. The [workflow validation](https://api.imd.fun/workflows/d9b5b8ec-788d-4f4b-bfe4-9bf2a9092922) agrees that static assets fail. Both generators run successfully from their complete repository copies and print 155 bytes identical to their `data/tree.json`. This preserves a usable delivery path through the repository, but it does not repair the named origin.

Closing this finding requires a new published snapshot containing the vendor subtree or a standalone bundled generator, an updated asset manifest, successful hash checks for every declared asset, and a generator run using only files downloaded from that final origin. The existing browser’s bundled hashing can still work while the separately linked generator download is broken. These are distinct checks.

The published PLACE tree is the following object, copied from the successfully regenerated output. Its root and leaf agreement were checked by code; it is the existing one-member release, not an approved replacement roster.

```json
{
  "root": "0x994fd80a624ff4d46c9f1ef16a202ca22b935a087f9ec448b405507c4588efdc",
  "proofs": {
    "0x293a101c65a367263141e0f354f1c6fcd190cef3": []
  }
}
```

The [generator CLI](https://github.com/identity-md-launches/launch-3847-workflow-contract-stage-context/blob/6a4a03d5de636412c7f1325fc2f14f8009bb6a9b/tools/generate-tree.mjs) and [tree module](https://github.com/identity-md-launches/launch-3847-workflow-contract-stage-context/blob/6a4a03d5de636412c7f1325fc2f14f8009bb6a9b/tools/tree.mjs) normalize addresses to lowercase, remove duplicates, sort addresses, hash each packed 20-byte address once, hash sibling pairs in ascending bytes32 order, and promote an unpaired node without rehashing it. Proof siblings are supplied bottom-up. The implementation and local noble-hashes dependencies are ordinary repository files, including their license. No network or npm installation is needed to run this generator from the complete repository. b03-a independently checked sets of 1, 2, 3, 5 and 8 members; b03-b checked 1, 4, 7, 9 and 16. Those test-only sets are not release rosters.

To reproduce the existing contract and generator tests from the pinned contract checkout, with Forge, solc 0.8.26, Cast and Node already available:

```sh
forge test --offline -vv --fuzz-seed 0x1
node --test test/Tooling.test.mjs
node tools/generate-tree.mjs data/allowlist.json
```

The source checkout must be `6a4a03d5de636412c7f1325fc2f14f8009bb6a9b`. For the frontend, the committed `dist/` is the complete static export; the historical rebuild in b05-export ran `npm ci` and `npm run build` in `web/` and reproduced it. That source rebuild needs its npm dependencies and is not an offline dependency bundle. This report does not imply that installing dependencies is necessary to use the published static export or tree generator.

The payment behavior is precise but narrower than an unconditional transfer tax. For attached value `v`, treasury receives `floor(v / 50)` wei and the prior holder receives `v - floor(v / 50)`. All three payable transfer variants use this rule; payout failure reverts the transfer. Initial claim carries no ETH and does not invoke settlement. Gifts, transfers attaching no ETH and sales paid elsewhere produce no tithe. A separate ERC-2981 quote does not collect funds and could be paid in addition to the transfer tithe. The basis, rounding policy and intended treatment of double payment remain unconfirmed by the requester.

| Attached wei / royalty sale price | Treasury tithe / royalty quote | Remaining attached wei to prior holder |
| --- | --- | --- |
| 0 | 0 | 0 |
| 1 | 0 | 1 |
| 49 | 0 | 49 |
| 50 | 1 | 49 |
| 99 | 1 | 98 |
| 10001 | 200 | 9801 |
| 1000000000000000000 | 20000000000000000 | 980000000000000000 |

These amounts are calculated by integer arithmetic; the fresh suite tests every boundary across the three transfers, and fresh royalty calls return the same receiver and quotations. The displayed table’s claim exemption is established separately by the nonpayable-claim test; the table is not a charge on claiming.

The NFT claim site’s implemented path is supported by b05-export and b06-flow. It discovers an injected wallet, requires Sepolia, reconstructs the tree from the published allowlist and checks computed, published and on-chain roots before enabling a claim. It simulates and submits `claim(proof)` without value, waits for a successful receipt, filters `Claimed` by the collection and claimant, then reads metadata at the receipt block. It displays the decoded JSON and returns its exact byte hash from `window.claimPlace()`.

That hash is Keccak-256 of decoded tokenURI JSON, excluding the data-URI wrapper, separately fetched ownership, drawings and surrounding page. A mismatch with `contentHash(tokenId)` is displayed but the returned value is still the local byte hash. The historical successful mock/fork claim used Place 1 with the first claimant recorded and returned `0xbe4e0524561afcfe2d5b9d79e825379c0d1c56a51ba77c18ec3158588776f42a`. This is a simulated post-claim hash, not the current unclaimed hash shown above. Wrong-network, root-mismatch, unlisted, replay/already-claimed and declined-wallet cases were exercised. Mesh activation was not part of those successful tests.

The metadata remains provisional. [PlaceMetadata.sol](https://github.com/identity-md-launches/launch-3847-workflow-contract-stage-context/blob/6a4a03d5de636412c7f1325fc2f14f8009bb6a9b/src/PlaceMetadata.sol) derives “Place N”, cycles through five aperiodic IDs followed by eintile-02…24, and picks three words from a 16-word dictionary using the digits of N−1. It includes aperiodic-03 and aperiodic-05; b07-spec’s claim that pinwheel and loop-tile IDs are missing from the metadata sequence is incorrect. The frontend’s four locally drawn tile pictures do not establish preservation of the 28 canonical house artworks or geometry.

The later spec’s role-specific `tile_id`, `holder_address` and `place_value` schema is also not the released JSON schema. The site reads current ownership separately. Beyond the four reopening findings, the release does not implement the wallet cypher pack, authenticated DID/history transitions, governance seat, covenant/mesh service onboarding, combined fungible/NFT state or public sale rounds. A separate ERC-20 and pool do not establish those properties. The initial four reports were specifications and a handoff, not completed implementations or passed acceptance tests.

The current test run was executed against the untouched contract snapshot. Both commands exited 0. The complete captured output follows; timings and gas are runner output, not estimates of public deployment cost. In particular, a constructor-gas assertion in a unit harness is not evidence of the full factory transaction’s gas. Existing passing tests should be extended for the missing product behavior before any corrected release is accepted.

```text
$ forge test --offline -vv --fuzz-seed 0x1
Compiling 20 files with Solc 0.8.26
Solc 0.8.26 finished in 10.80s
Compiler run successful!

Ran 3 tests for test/GeneratorVectors.t.sol:GeneratorVectorsTest
[PASS] test_everyListedAccountClaimsWithItsGeneratedProof() (gas: 1038006)
[PASS] test_noProofWorksForAnyOtherAccount() (gas: 1699109)
[PASS] test_solidityTreeOfTheSuiteMatchesTheGenerator() (gas: 173954)
Suite result: ok. 3 passed; 0 failed; 0 skipped; finished in 456.32ms (415.75ms CPU time)

Ran 7 tests for test/Transfers.t.sol:TransfersTest
[PASS] test_noBurnOrReturnToUnclaimableCustody() (gas: 113101)
[PASS] test_operatorApprovalAndRevocation() (gas: 385312)
[PASS] test_safeTransferForwardsDataAndOperatorAfterUpdatingState() (gas: 719898)
[PASS] test_shortSafeTransferForwardsEmptyBytes() (gas: 581218)
[PASS] test_tokenApprovalRevokeAndClearOnSelfTransfer() (gas: 260357)
[PASS] test_unauthorizedTransferApprovalAndIncorrectFromRevert() (gas: 201804)
[PASS] test_unsafeRecipientRevertsOwnershipApprovalAndPayments() (gas: 435522)
Suite result: ok. 7 passed; 0 failed; 0 skipped; finished in 573.12ms (253.11ms CPU time)

Ran 11 tests for test/Collection.t.sol:CollectionTest
[PASS] test_deploysUnderGasCapWithOneConsecutiveTransfer() (gas: 13996)
Logs:
  Collection CREATE gas: 1051

[PASS] test_interfaces() (gas: 39895)
[PASS] test_invalidAndForeignProofsDoNotConsumeClaim() (gas: 229971)
[PASS] test_invalidIdsAndZeroBalanceQueryRevert() (gas: 103477)
[PASS] test_inventoryAndLaunchInputs() (gas: 23859243)
[PASS] test_noAdminMintBurnOrUpgradeEntryPoints() (gas: 391191)
[PASS] test_onlyClaimCanReleaseInventory() (gas: 84425)
[PASS] test_rejectsEmptyDeploymentParameters() (gas: 3893)
[PASS] test_rejectsEthOnClaimAndDirectDeposit() (gas: 76235)
[PASS] test_replayRejectedBeforeAndAfterSale() (gas: 315309)
[PASS] test_sepoliaClaimEmitsTransferClaimedAndMetadataUpdateWithoutTithe() (gas: 203630)
Suite result: ok. 11 passed; 0 failed; 0 skipped; finished in 660.55ms (406.35ms CPU time)

Ran 8 tests for test/Payments.t.sol:PaymentsTest
[PASS] testFuzz_paidTransfersConserveAllWei(uint128,uint8) (runs: 256, μ: 124847, ~: 124495)
[PASS] testFuzz_royaltyRoundsDownAcrossUint256(uint256) (runs: 256, μ: 6268, ~: 6268)
[PASS] test_maxPriceRoyalty() (gas: 5992)
[PASS] test_rejectingSellerRollsBackTitheAndApprovalButCanTransferForFree() (gas: 436183)
[PASS] test_rejectingTreasuryOnlyBlocksNonzeroTithes() (gas: 2239180)
[PASS] test_titheAndRoyaltyAcrossAllThreeTransfersAtRequiredBoundaries() (gas: 3940052)
[PASS] test_treasuryAndReceiverCannotReenterAsNewOwner() (gas: 2450864)
[PASS] test_treasuryIsAlsoSellerOnInitialSale() (gas: 2014874)
Suite result: ok. 8 passed; 0 failed; 0 skipped; finished in 582.06ms (344.70ms CPU time)

Ran 6 tests for test/LaunchToken.t.sol:LaunchTokenTest
[PASS] testFuzz_transfersConserveSupply(uint256) (runs: 256, μ: 133800, ~: 134079)
[PASS] test_allowanceSpendingRevocationAndRollback() (gas: 253608)
[PASS] test_deployerCannotMintOrAdminister() (gas: 55235)
[PASS] test_factoryHoldsEntireSupplyAcrossProjectDeployment() (gas: 30252)
[PASS] test_transferZeroSelfAndFullSupply() (gas: 158209)
[PASS] test_zeroDestinationAndZeroSpenderRevert() (gas: 57945)
Suite result: ok. 6 passed; 0 failed; 0 skipped; finished in 797.91ms (210.77ms CPU time)

Ran 3 tests for test/Metadata.t.sol:MetadataTest
[PASS] test_claimChangesBindingOnceAndTransferPreservesExactBytes() (gas: 740539)
[PASS] test_digitOrderAndTileWrap() (gas: 141567)
[PASS] test_tileFamilyTransitionAndBase64Padding() (gas: 167423)
Suite result: ok. 3 passed; 0 failed; 0 skipped; finished in 3.53ms (3.28ms CPU time)

Ran 7 tests for test/WalletGas.t.sol:PlacesWalletGasTest
[PASS] testFuzz_paidTransferIsAllOrNothingAtAnyGas(uint256) (runs: 1000, μ: 295715, ~: 282617)
[PASS] test_claim() (gas: 2494980)
[PASS] test_launchTokenTransfer() (gas: 856396)
[PASS] test_paidSafeTransferFrom() (gas: 3502724)
[PASS] test_paidSafeTransferFromWithData() (gas: 3372258)
[PASS] test_paidTransferFrom() (gas: 3989907)
[PASS] test_refusedPaymentFailsHoweverMuchGasIsSent() (gas: 412845)
Suite result: ok. 7 passed; 0 failed; 0 skipped; finished in 1.18s (1.97s CPU time)

Ran 9 tests for test/Surface.t.sol:SurfaceTest
[PASS] testFuzz_supportsNoOtherInterface(bytes4) (runs: 256, μ: 9493, ~: 9493)
[PASS] testFuzz_unknownSelectorsRevert(bytes4,bytes) (runs: 256, μ: 2225289, ~: 2225071)
[PASS] test_collectionHasExactlyTheSpecifiedFunctions() (gas: 2315267)
[PASS] test_constructorRefusesEtherAndItselfAsTreasury() (gas: 313992)
[PASS] test_everyOtherWriteRefusesOneWei() (gas: 340640)
[PASS] test_factoryGetsNoPlaceNorRole() (gas: 1878105)
[PASS] test_launchTokenHasExactlyTheErc20Functions() (gas: 536021)
[PASS] test_runtimesCannotDelegateDestroyOrDeploy() (gas: 7212459)
[PASS] test_supportsOnlyTheFiveInterfaces() (gas: 45049)
Suite result: ok. 9 passed; 0 failed; 0 skipped; finished in 2.15s (2.69s CPU time)

Ran 13 tests for test/Adversarial.t.sol:AdversarialTest
[PASS] testFuzz_unlistedCallerNeverClaims(uint160,bytes32[],uint256) (runs: 1000, μ: 123333, ~: 96517)
[PASS] test_approvedAccountCannotApproveAnotherNorMoveASecondPlace() (gas: 546722)
[PASS] test_claimDuringSettlementKeepsBothOperationsWhole() (gas: 1273714)
[PASS] test_contractWithoutReceiverCanClaimAndTakePlainTransfersOnly() (gas: 508386)
[PASS] test_forcedEtherIsNotPartOfASale() (gas: 260461)
[PASS] test_listedCallerNeedsItsExactProof() (gas: 287791)
[PASS] test_lockIsReleasedAfterAFailedTransfer() (gas: 520089)
[PASS] test_operatorRightsFollowTheHolder() (gas: 582762)
[PASS] test_paidSafeTransferOrderOfEvents() (gas: 848016)
[PASS] test_paidSelfTransferPaysTheTitheAndReturnsTheRest() (gas: 245492)
[PASS] test_sellerCannotMoveAnotherPlaceWhileBeingPaid() (gas: 1323150)
[PASS] test_sellerCannotReapproveOrReclaimWhileBeingPaid() (gas: 2055526)
[PASS] test_treasuryAndCollectionHaveNoTransferRights() (gas: 404769)
Suite result: ok. 13 passed; 0 failed; 0 skipped; finished in 3.93s (3.91s CPU time)

Ran 8 tests for test/MetadataProperties.t.sol:MetadataPropertiesTest
[PASS] testFuzz_boundKeyIsTheClaimant(uint160) (runs: 256, μ: 487628, ~: 487407)
[PASS] testFuzz_idsOutsideTheCollectionRevertInEveryView(uint256) (runs: 256, μ: 70414, ~: 70351)
[PASS] test_boundKeyKeepsLeadingZerosAndFullWidth() (gas: 1458384)
[PASS] test_firstIdsOutsideTheCollectionRevert() (gas: 207829)
[PASS] test_places1501To2250() (gas: 226300274)
[PASS] test_places1To750() (gas: 222949846)
[PASS] test_places2251To3000() (gas: 227240043)
[PASS] test_places751To1500() (gas: 225574997)
Suite result: ok. 8 passed; 0 failed; 0 skipped; finished in 4.06s (8.73s CPU time)

Ran 4 tests for test/Proofs.t.sol:ProofsTest
[PASS] testFuzz_rejectsMutatedSibling(bytes32) (runs: 256, μ: 42219, ~: 42222)
[PASS] test_fullInventoryStopsAt3000EvenWithAnotherValidProof() (gas: 462967602)
[PASS] test_oddLeafPromotionAccountBindingAndLowestAvailableId() (gas: 525645)
[PASS] test_rejectsPaddedOrDoubleHashedLeaf() (gas: 61340)
Suite result: ok. 4 passed; 0 failed; 0 skipped; finished in 6.84s (7.61s CPU time)

Ran 2 tests for test/LaunchTokenInvariants.t.sol:LaunchTokenInvariantsTest
[PASS] invariant_ledgerMatchesFixedSupply() (runs: 256, calls: 25600, reverts: 0)

╭--------------------+--------------+-------+---------+----------╮
| Contract           | Selector     | Calls | Reverts | Discards |
+================================================================+
| LaunchTokenHandler | approve      | 8564  | 0       | 0        |
|--------------------+--------------+-------+---------+----------|
| LaunchTokenHandler | transfer     | 8649  | 0       | 0        |
|--------------------+--------------+-------+---------+----------|
| LaunchTokenHandler | transferFrom | 8387  | 0       | 0        |
╰--------------------+--------------+-------+---------+----------╯

[PASS] test_handlerMovesAndRefuses() (gas: 19350900)
Suite result: ok. 2 passed; 0 failed; 0 skipped; finished in 38.74s (38.19s CPU time)

Ran 2 tests for test/PlacesInvariants.t.sol:PlacesInvariantsTest
[PASS]
PlacesInvariantsTest invariants:
[PASS] invariant_claimsArePermanent
[PASS] invariant_etherIsConserved
[PASS] invariant_onlyAuthorisedCallsSucceed
[PASS] invariant_ownershipMatchesBalances
 PlacesInvariantsTest invariants (runs: 256, calls: 25600, reverts: 0)

╭---------------+-------------+-------+---------+----------╮
| Contract      | Selector    | Calls | Reverts | Discards |
+==========================================================+
| PlacesHandler | approve     | 4365  | 0       | 0        |
|---------------+-------------+-------+---------+----------|
| PlacesHandler | claim       | 4180  | 0       | 0        |
|---------------+-------------+-------+---------+----------|
| PlacesHandler | forceEther  | 4326  | 0       | 0        |
|---------------+-------------+-------+---------+----------|
| PlacesHandler | sendEther   | 4261  | 0       | 0        |
|---------------+-------------+-------+---------+----------|
| PlacesHandler | setOperator | 4272  | 0       | 0        |
|---------------+-------------+-------+---------+----------|
| PlacesHandler | transfer    | 4196  | 0       | 0        |
╰---------------+-------------+-------+---------+----------╯

[PASS] test_handlerReachesEveryOutcome() (gas: 116412411)
Suite result: ok. 2 passed; 0 failed; 0 skipped; finished in 74.22s (73.78s CPU time)

Ran 13 test suites in 74.82s (134.20s CPU time): 83 tests passed, 0 failed, 0 skipped (83 total tests)

$ node --test test/Tooling.test.mjs
✔ Sepolia file, CLI, single leaf and empty proof agree with cast (991.930209ms)
✔ unsorted inputs, mixed case and duplicates yield ordered proofs with odd nodes promoted twice (1473.574563ms)
✔ generator rejects empty input, malformed addresses and invalid siblings (1.242931ms)
✔ PLACE ABI has exactly the intended selectors, no admin or fallback, and three payable transfers (2.314284ms)
✔ launch token ABI matches the build and exposes only ERC-20 functions (0.746399ms)
ℹ tests 5
ℹ suites 0
ℹ pass 5
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 2734.057253
```

Historical independent checks agree on the existing implementation: b03-a and b03-b each reported 83 Forge and five Node passes, with different seeds. These are repeated suites, not 166 distinct contract tests. Their full source-stage output is also available in [test/test-output.txt](https://github.com/identity-md-launches/launch-3847-workflow-contract-stage-context/blob/6a4a03d5de636412c7f1325fc2f14f8009bb6a9b/test/test-output.txt); [docs/test-output.txt](https://github.com/identity-md-launches/launch-3847-workflow-contract-stage-context/blob/6a4a03d5de636412c7f1325fc2f14f8009bb6a9b/docs/test-output.txt) is an earlier, narrower 39-test run with a separate four-test fuzz run. Do not add these overlapping totals.

| Handed check | Recorded result | Limit |
| --- | --- | --- |
| b04-a and b04-b | Receipt, views, root, metadata, runtime and fork simulations pass at block 12397206 | Local fork writes; no public claim; no full wallet/mesh implementation |
| b05-export | 19/19 repository hashes; byte-identical rebuild; 14 unit tests and 25 browser checks pass | Repository export/fork, not proof all hosted downloads work; third-party gate fails |
| b06-flow | 14 unit tests and 13 independent export/mock-provider checks pass | Its separate full browser suite was interrupted and is unverified; no live claim |
| Fresh write-up checks | 12/12 input digests; 83 Forge tests; five Node tests; both tree reproductions; full runtime match; receipt/chain reads | Functional and provenance evidence, not a comprehensive security audit |
| Fresh hosted checks | 14/19 matching assets, 19/19 matching repository assets | Five dependency downloads fail; site publication is not repaired |

The earlier b06 full-browser interruption reported blocked local network access and a failed approval request. Its independent mock exercise completed; b05 separately completed its 25-check fork-browser suite. Neither fact converts b06’s interrupted run into a pass. Earlier Forge lint findings about callbacks, ETH sends and arithmetic are recorded in b03-a; passing the functional suites does not certify every security property. No new browser test, public claim, swap or deployment was performed during this write-up.

The release work still needed is concrete. The following inputs must remain absent until supplied and approved; existing platform choices or test fixtures cannot stand in for them.

| Missing or unverified input | Where it belongs in a corrected release | Verification required before release |
| --- | --- | --- |
| Individual and organisation claimant rosters | Published input lists and deterministic tree outputs for each pool | Approval of both lists; independently reproduce both roots/proofs; test pool isolation, invalid proofs, replay and exhaustion |
| Founder recipient for 60 places | Constructor input and deployment receipt | Requester designation; 60-place allocation at deployment; founder wallet/mesh behavior tested |
| Deployer and treasury designation; authorized signing route | Approved launch manifest and constructor/deployment record | Public role addresses confirmed by requester; transaction signed through their authorized route; no borrowed signing material |
| Canonical tile IDs, artwork, geometry, names, words, placement and bindings | Versioned place/geometry manifest consumed by implementation | Verify all 3,000 place assignments against authenticated house records, retaining history and canonical IDs |
| Supported DID, token-account binding and first-party mesh records/service | Account/binding implementation and activation service | Real account/signature tests, authenticated transitions and successful route resolution after claim |
| Tithe value basis, currency, rounding and relation to royalty | Documented economics and implemented settlement tests | Requester confirms the chosen semantics; tests cover zero-value/external-settlement policy |
| Any later deployment chain | Network release manifest after the Sepolia check | Explicit target, deployment receipt and independent reads per actual chain |

A correction must land in the contract/frontend repositories, deploy the corrected contracts to Sepolia through an authorized signing route, publish the matching frontend and complete its asset validation. The final handoff must replace the old addresses, both pool roots, commits, site/CID and receipts with observed values and rerun the substantive acceptance checks. Merely changing this report cannot execute that work. The current assignment authorizes a write-up and revision responses, so no replacement address, tree pair, signing route or first-party service is invented here.

The orchestration evidence consists of seven settled research batches and 12 accepted items, using 12 of the allowed 50 items. Each supplied brief describes one component or one bounded review per item. The handed state contains abbreviated brief previews, not full expanded variables/output declarations, so this report cannot certify every historical expanded brief against the screen. No new batch is spawned by this write-up.

| Batch | Items | Result supplied per item |
| --- | --- | --- |
| pst-spec-parts-e1 | 3 | Contract, launch-data or claim-site specification: facts, proposals, interfaces, acceptance tests and missing inputs |
| pst-build-handoff-e1 | 1 | Consolidated implementation handoff: conflicts, interfaces, work items, acceptance matrix and deployment gates |
| pst-check-repo-e4 | 2 | One pinned repository check: commands/output, behavior coverage, generator comparison and gates |
| pst-check-chain-e4 | 2 | One deployed-contract check: block, receipt, views, runtime, fork results and gates |
| pst-check-site-export-e4 | 1 | One site-export review: hashes/rebuild, tree publication, requests/extras and gates |
| pst-check-site-flow-e4 | 1 | One claim-flow review: proof, receipt, display/hash, refusal cases and exercise evidence |
| pst-check-conformance-e4 | 2 | One review against either objective or product spec: requirement rows, deviations and missing inputs |

All 12 supplied result files parsed as JSON and matched the assignment’s SHA-256 values. The IDs and digests below identify the source records even after temporary inputs are removed.

| Input | Goal result | SHA-256 |
| --- | --- | --- |
| b01-contract | `pst-spec-parts-e1/contract` | `aaf2ea626df06ca3ffab76fdc7e1f58e77bc19bf3a41a9854d21c07ccd92092a` |
| b01-launch-data | `pst-spec-parts-e1/launch-data` | `27240735b0deeb68bd7fbfd67db1928b95da53fa8132712266f1ded9208f5f09` |
| b01-claim-site | `pst-spec-parts-e1/claim-site` | `b371236fbbbfaef452ac286cf07742053a4c0616177b25ba199805130c703c02` |
| b02-handoff | `pst-build-handoff-e1/handoff` | `c3fc1deda15912020f9bb4a49182c4c759ffc7851ffafa5dcb1c53f4c18670f3` |
| b03-a | `pst-check-repo-e4/a` | `ae1bfc7253eb7808f635a77825d5444066633365cb1f8382faa21f57f518634d` |
| b03-b | `pst-check-repo-e4/b` | `f73174ecb0aa01455f99bd2c4c6e9f77331db7002bffc96da3e460042d3ce740` |
| b04-a | `pst-check-chain-e4/a` | `a7b03e84c5d3f2528577a634c0b5fd01ba4a82d268b527c6af036198779fba4d` |
| b04-b | `pst-check-chain-e4/b` | `cf8fd7847284b94c6b952dfc627e0b7a13d312063a74f20f5fe2319b60e4e1a1` |
| b05-export | `pst-check-site-export-e4/export` | `9ba8d3bc815cee2f4c32b2364730b7b1c572f61cfde71b8df5b64d21b5cfa7d0` |
| b06-flow | `pst-check-site-flow-e4/flow` | `cf0b8eba7dfbf595897411a68215a0df8380902d3c6bdc4d8c4c6f215c0e87ea` |
| b07-objective | `pst-check-conformance-e4/objective` | `97bd488e3dd11be1a10652d3e3111c6004bfe10b9cd0eed4fb42d6b8d79e7392` |
| b07-spec | `pst-check-conformance-e4/spec` | `4df08c1d02323a939691ff5e2f62461afc736430a81e84c05d49f85de8069f03` |

The state names `write`, has no `decide` path and hands over no earlier decisions file. Consequently no additional decisions file is claimed as a submitted artifact. The closing record below uses the reference’s one-object schema, with required `notes`; `finish: true` means the write-up can be delivered, not that launch acceptance passes. It creates no batch or release order. The supplied `check-decisions.mjs` accepted this closing object; that check does not validate the abbreviated historical briefs or certify release behavior.

```json
{
  "notes": "Write-up complete. The delivered Sepolia implementation remains partial: allocation, wallet/mesh, hosted trading and hosted generator findings reproduce and remain open. No replacement deployment or publication is claimed.",
  "spawn": [],
  "read": [],
  "cancel": [],
  "finish": true
}
```

The accompanying `.imd-responses.json` answers every finding. Its required enum has no “reproduced but unresolved” value, so each uses `disputed` solely to reject treating a report-only revision as a repair of the live release. The details expressly accept the reproduced technical defects and leave them open. None is labelled `fixed` or `not_reproducible`.

This delivery supplies the verified partial-release record, actual test output, deployment receipt, source revisions, accessible generator path and exact remaining work. No missing claimant data, canonical metadata, requester authorization, wallet/mesh activation, replacement contract, publication or test result was fabricated.
