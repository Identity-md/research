# Personal Superposition Token (P$T): what the goal delivered

Written 2026-12-23, after the goal's fifth and last episode. Everything marked "checked for this write-up" I ran myself on 2026-12-23 between 17:25 and 17:45 UTC; everything else is cited to the batch result it comes from.

## 1. Outcome

The collection is built, tested, and **live on Sepolia**. The claim site is built and works against the live contract, but **I could not confirm that it is published**: the release's site stage had only just started when this was written.

| The goal asked for | Status | Where |
|---|---|---|
| ERC-721 `place`, 3,000 pre-minted at deploy, Sepolia | **Live.** `0x55353BD27aa85f6a925217E4DEB8588caAA0Ccfd`, all 3,000 ids owned from the deployment block | §2, §3 |
| 2% ERC-2981 royalty to the treasury, no transfer fee | **Live and tested.** `royaltyInfo` returns the treasury and `salePrice / 50`; the contract has no payable function | §3, §5 |
| Merkle claim, leaf `keccak256(abi.encodePacked(address))`, sorted pairs | **Live and tested.** The test member's empty proof is accepted on chain; nobody has claimed yet | §3, §5 |
| Tests: valid / invalid / replay claim, exact 2%, no fee, ids 1..3000 | **Delivered, passing** (116 Foundry tests on the released revision, 65 on the trunk) | §5 |
| The Sepolia deploy receipt | **Delivered**: the mined receipt is in Appendix A, with the checks made on it in §3 | §3, App. A |
| The tree generator | **Delivered**: `tools/tree/`, regenerates the committed bundle byte for byte | §6 |
| Self-contained claim site showing each place's SHA-256 receipt | **Built and checked against the live contract; publication not confirmed** | §7 |
| A README for mainnet | **Delivered**: `docs/mainnet.md` and `README.md` | §8 |

Three things a reader should know before relying on this:

1. **The deployed code is not the trunk commit.** The release adapted the trunk before deploying (fixes from its own review and 51 more tests, §4.3). The deployed bytecode is the build of the release repository at `c3e8c34`, not of the trunk at `451be06`.
2. **The design page changed while the goal ran**, and I followed the changed version: two claim pools and 60 founder places (§9). The objective's own words are all still met.
3. **Nothing of the house's art, tile ids, words, mesh, terms, voting, quote or sale is built.** None of it was published (§10).

## 2. Repositories and commits

| What | Repository | Commit |
|---|---|---|
| The goal's trunk (the code the waves built) | https://github.com/identity-md-launches/goal-3848-build-personal-superposition-token | `451be064099efbc03025e25a6d146b4be2907606` |
| The release, contracts stage (the revision that was deployed) | https://github.com/identity-md-launches/launch-3854-workflow-contract-stage-context | `c3e8c341ec5fd43904d2578188d3de2cda164eb9` |
| The release, site stage (opened 17:25:33 UTC, no commit of its own yet when checked) | https://github.com/identity-md-launches/launch-3857-workflow-frontend-stage-context | starts at `c3e8c34` |

The release repository's history contains every trunk commit up to `451be06`, then nine release commits ending at `c3e8c34` (2026-12-23 17:23:32 UTC).

**How I know launch 3854 is this goal's release.** The goal's last episode opened one child, `workflow.open` under the key `pst-release-2` (source: trunk, one deployment, Sepolia, with its site). I was not handed that child's record or result for this write-up, so I identified it from public evidence instead:

- the release repository is built on the goal's trunk commits;
- the deployment transaction's calldata names launch number 3854, kind `evm_contracts`, the repository URL above and commit `c3e8c341…4eb9`, and a launch-record log in the same receipt repeats them;
- the contract's code is the build of that commit (§3.2).

Paths below are the same in both repositories unless a commit is named.

## 3. The Sepolia deployment

### 3.1 Facts

| | |
|---|---|
| Chain | Sepolia, chainId 11155111 |
| Collection (`Place`) | `0x55353BD27aa85f6a925217E4DEB8588caAA0Ccfd` · [explorer](https://sepolia.etherscan.io/address/0x55353bd27aa85f6a925217e4deb8588caaa0ccfd) |
| Deployment transaction | `0x4384b6c85a9e23047d5d68f9793f6d6aae8296092d74d290d6a946ce8efb4bc4` · [explorer](https://sepolia.etherscan.io/tx/0x4384b6c85a9e23047d5d68f9793f6d6aae8296092d74d290d6a946ce8efb4bc4) |
| Block | 12,397,600, hash `0x3cdce83eb6d099cfe8ca6fa6e3c189aabc2ac5ce5952692419ee41a0d8d06ee9`, 2026-12-23 17:24:48 UTC, transaction index 127 |
| Status | `0x1` (success), value 0 |
| Sender | `0xcecc29b037f5064fcdf45a5c318f132ef76aa551` (the launch network's deployer) |
| To | launch factory `0x84cf2bc1dc2af577dba5d62e26f90d041ca38f7a` |
| Creation | CREATE2 by the factory, salt `0x056e7170ef83127b3f848c515259a45718894c32d57c00e3dfdd6fcbc8b6b155` = `keccak256(abi.encode(3854, 0))` |
| Constructor | `Place(individualsRoot_, organisationsRoot_, founder_)` = (test root, test root, `0x293a101C65A367263141E0F354f1c6fCD190CEf3`) |
| Test root (both pools) | `0x2d28386345be0603e2ca44176202d283b31533202b8070b80db670540dea8bb8` = `keccak256(abi.encodePacked(0x4e0fA57Bde726079356537E2F34d671E9F41ADbc))`, proof `[]` |
| Treasury (royalty recipient, sole test member) | `0x4e0fA57Bde726079356537E2F34d671E9F41ADbc` |
| Founder (holds ids 1..60) | `0x293a101C65A367263141E0F354f1c6fCD190CEf3`, the launch's owner as the release resolved `$owner` (§9) |
| Runtime code | 18,602 bytes, Keccak-256 `0x527932bee4b154c4ec1445b43d05462dfe7cfa04f8397e03dccd3009ca6970cf` |
| Init code with arguments | 19,327 bytes, Keccak-256 `0x34c4f05f05e3cdfe5bf82613bbd9680ee97d9365163416625431c23398da9051` |
| Gas used | 32,238,966 at 50,000,102 wei: 0.001611951588374532 Sepolia ETH (block gas limit 200,000,000) |
| Logs | four: two `ConsecutiveTransfer` from the collection (1..60 to the founder, 61..3000 to the collection), one launch record, one factory record naming the collection |

The full mined receipt is Appendix A.

### 3.2 What I checked on chain, and how

All reads only; nothing was sent or signed, and the test member's two claims are untouched. Anyone can repeat these against a public Sepolia endpoint such as `https://ethereum-sepolia-rpc.publicnode.com` (reads at the deployment block need an archive endpoint once about 128 blocks have passed).

**(a) The goal's own verifier, run on the real deployment.** `ops/verify-deployment.mjs` from the release at `c3e8c34`, with the artifact I built from that commit (Foundry 1.9.0, solc 0.8.26), `tools/tree/sepolia-groups.json`, the founder, the factory and the CREATE2 creation data above:

> `Verified 6095 checks for 0x55353bd27aa85f6a925217e4deb8588caaa0ccfd at block 12397600.` Exit 0, 6,065 chain reads, `initCodeVerified: true`.

The 6,095 checks, all passing, are 6,052 of state (every owner 1..3000, both roots and proof paths, counters, royalty, interfaces, metadata and SHA-256 receipts, read by the deployment block's hash), 9 of creation, 7 of the block, 6 of the receipt, 6 of events, 5 of the transaction, 4 of the tree, 3 of code, 2 of the chain and 1 of the founder. It ran at its default depth of 12 confirmations. One caveat: the command line accepts only an HTTPS endpoint, and I ran its unchanged checks through the test hook `main(argv, {makeRpc})` over the provider I had. The salt was not given to me: I found it by trying `keccak256(abi.encode(launch number, index))`, and the verifier confirmed that it derives the collection's address.

**(b) My own independent reads**, at block 12,397,605 (hash `0x60f74719e06cad2fa9142e8991e3ede62727a3e7e7c2bb32cc91a8ebd580d595`) and at the deployment block:

| Check | Result |
|---|---|
| Receipt | status 1, block and hash as above, 4 logs, both `ConsecutiveTransfer` logs from the collection |
| Code before the block | empty at block 12,397,599 |
| Code equals the build of `c3e8c34` | yes, byte for byte outside the four immutables, which hold the two roots, the founder and chain id `0xaa36a7` |
| Creation code in the transaction | the build's creation code plus the 96 argument bytes appear verbatim in the calldata |
| `name()`, `symbol()`, `totalSupply()` | `place`, `P$T`, 3000 |
| `treasury()`, `founder()` | the treasury; `0x293a…CEf3` |
| `individualsRoot()`, `organisationsRoot()` | both the test root |
| `ownerOf(i)` for every i in 1..3000, at the deployment block | 1..60 the founder (60), 61..3000 the collection (2,940), no other owner |
| `ownerOf(0)`, `ownerOf(3001)` | revert `InvalidId()` |
| `balanceOf` founder / collection / treasury | 60 / 2,940 / 0 |
| `nextIndividualId()`, `nextOrganisationId()` | 61, 1531: nobody has claimed |
| `royaltyInfo(1, p)` for p = 0, 1, 49, 50, 99, 100, 10000, 10^18, 2^256−1 | recipient always the treasury; amount 0, 0, 0, 1, 1, 2, 200, 2·10^16, ⌊(2^256−1)/50⌋: exactly `p / 50` each time |
| `supportsInterface` | true for ERC-165, ERC-721, ERC-721 metadata, ERC-2981; false for `0xffffffff` |
| `isIndividual(treasury, [])`, `isOrganisation(treasury, [])` | true, true; both false for the founder |
| Simulated `claimIndividual([])` and `claimOrganisation([])` from the treasury (`eth_call`, nothing sent) | would return ids 61 and 1531 |
| The same from the founder and from an outsider | revert `InvalidProof()` |
| Ether held by the collection | 0 |
| Logs from the collection, deployment block to block 12,397,605 | only the two creation logs: no transfer, no claim |
| SHA-256 of the decoded `tokenURI` bytes against `receiptOf`, ids 1, 2, 60, 61, 62, 1530, 1531, 3000 | equal for all eight (Appendix B) |

**Not checked:** I did not look at the contract's source verification on Etherscan. On Sourcify it was unverified when I looked (`match: null`). I did not wait for finality: the checks ran 5 to 37 blocks after the deployment.

### 3.3 Two warnings from the deployment

- **Gas.** The deployment used 32.2 million gas. The release's local rehearsal estimated 4.18 million (`ADAPTATION.md`). I did not establish why; an earlier item saw the same kind of gap between older and newer fork rules on a local node (`pst-integrate/verifier`). Any mainnet cost estimate must come from a live estimate on the target chain, not from the figures in `docs/deploy.md`.
- **The repository still says "pending".** `README.md` at `c3e8c34` opens with "Sepolia (11155111) is pending" and quotes test counts of an older commit. The mined receipt and the verifier's evidence are not committed to either repository: the goal had no episode left to land them. They are in this report and can be regenerated with the command in §11.

## 4. What was built

### 4.1 The collection (`src/Place.sol`, `src/collection/Encoding.sol`)

- **Supply.** The constructor creates all 3,000 places and emits `ConsecutiveTransfer(1, 60, 0, founder)` and `ConsecutiveTransfer(61, 3000, 0, collection)`. There is no mint, burn, admin or pause function, and nothing payable: no payable function, `receive` or fallback. The constructor calls no other contract and refuses a zero root, a zero founder, or itself as founder.
- **Ids.** 1..60 the founder's, never claimed. 61..1530 the individuals' pool. 1531..3000 the organisations' pool.
- **Claim.** `claimIndividual(bytes32[])` and `claimOrganisation(bytes32[])`. The leaf is `keccak256(abi.encodePacked(msg.sender))`, hashed once; each sibling is folded in sorted order. A valid claim transfers the pool's next id to the caller, free. One claim per address per pool, even after the place is sold. Errors: `InvalidProof`, `AlreadyClaimed`, `SoldOut`. **No proof reserves an id**: an address-only leaf cannot name one, and the site says so.
- **Royalty.** `royaltyInfo(id, price)` returns the treasury (a constant in the code) and `price / 50`, rounded down. Transfers move no value.
- **Content receipt.** `tokenURI(id)` is base64 JSON with the keys `id, chainId, collection, name, tile_id, holder_address, words, place_value, bound_key`, in that order. `receiptOf(id)` is the SHA-256 of exactly those decoded bytes. `tile_id` and `words` are null (no data exists, §10); `place_value` is 1; `holder_address` is null while the collection holds the place; `bound_key` is the original claimant or null. The receipt changes whenever the holder changes.
- **Token accounts** (`src/accounts/`). Each claim creates, by CREATE2 from the collection, one `PlaceAccount` for the place: a CALL-only wallet controlled by the place's current owner, directly or by signature (ERC-1271). A founder place's owner can create one with `activateAccount(id)`. Transfers are checked against ownership cycles. This comes from the design page (§1b, §1c), not from the objective's summary.

### 4.2 Around it

| Path | What it is | Result it comes from |
|---|---|---|
| `tools/tree/` | Tree generator, vectors, the Sepolia bundle | `pst-foundation/tree`, `pst-pools/tree` |
| `test/vectors/` | Generator-made proofs run through Solidity | `pst-integrate/vectors`, `pst-pools/contracts` |
| `script/Sepolia.s.sol`, `tools/deploy/export.mjs`, `docs/deploy.md` | Non-broadcasting rehearsal and export of launch inputs | `pst-integrate/deploy`, `pst-pools/ops` |
| `ops/` | Read-only deployment verifier and site packager | `pst-foundation/deployment-evidence`, `pst-integrate/verifier`, `pst-pools/ops` |
| `site/` | The claim site | `pst-foundation/claim-site`, `pst-pools/site` |
| `README.md`, `docs/mainnet.md` | Release steps and the mainnet README | `pst-pools/readme` |
| `src/records/PlaceRecords.sol` | Seat records with DID assertions. Tested, **not inherited by the deployed contract** (it would add 5,520 bytes) | `pst-integrate/records` |
| `site/lib/pack.js`, `places.js`, `services.js` | Optional pack transport, pinned place-data resolver, service status. Tested, **not loaded by the page** | `pst-integrate/transport`, `places`, `services` |

### 4.3 What the release changed before deploying

The release reviewed the trunk and changed it before deployment (`ADAPTATION.md` at `c3e8c34`). `tools/tree/`, `site/`, the `ops/` code and `foundry.toml` are unchanged from the trunk; `src/Place.sol`, `src/accounts/` and `src/records/` changed, and `docs/abi/Place.json`, `launch.json`, `ADAPTATION.md`, `src/accounts/OwnerSignature.sol`, `test/properties/` and a vendored `forge-std` under `test/vendor/` were added.

| Finding, as the release recorded it | What changed |
|---|---|
| Medium: an approval granted by a place's account survived the place's transfer (two reports, the second for a wallet not created by the collection) | ERC-721 approvals are now bound to the move counters of the places that control each party; `test/collection/Wallet.t.sol` covers it |
| Low: an owner key's signature failed once the owner installed an EIP-7702 delegation | Shared low-s ECDSA check in `src/accounts/OwnerSignature.sol` |
| Low: a wallet bound to id 0 of another collection was refused | Id 0 is refused only for this collection |
| Info: the rehearsal guard refused the launch owner as founder | The rehearsal uses the approved founder |

Three findings were reproduced and **left unchanged, documented in `docs/accounts.md`**: owner signatures validate only through two nested place accounts (the 50,000-gas ERC-1271 allowance); a signed CALL binds no gas amount, so a target that swallows a failed inner call can spend the nonce without doing the work; and a place sent to the predicted account address of an unclaimed pool place stays there. These concern the token accounts, not the claim, royalty or supply.

Sizes at `c3e8c34`: `Place` runtime 18,602 bytes (limit 24,576), creation code 19,231 plus 96 of arguments (limit 49,152), `PlaceAccount` runtime 7,017. At the trunk they were 17,693, 18,322 and 6,981 (`pst-pools/contracts`).

## 5. Tests

### 5.1 The six tests the goal names

All in `test/collection/Place.t.sol`. Line numbers are for the released revision `c3e8c34`, with the trunk's `451be06` in brackets.

| Asked for | Test | What it asserts |
|---|---|---|
| Valid claim | `testIndividuals` l.171 [154], `testOrganisations` l.175 [158], `testMemberOfBothGroups` l.116 [114] | A member with its proof receives the pool's first id (61 or 1531), the next member the next id; a member of both trees takes one place from each pool, the Sepolia shape |
| Invalid claim | the same two, through `checkGroup` | `InvalidProof` for: no proof, another member's proof, a non-member presenting a proof, a sibling with one bit flipped, a valid proof presented to the other pool, the other tree's member |
| Replay | the same two | `AlreadyClaimed` on a second claim, and again after the claimant has transferred the place away |
| Exact 2% royalty | `testFuzzRoyalty` l.324 [307] (256 runs), `testRoyaltyEdges` l.332 [315] | Recipient is the treasury; amount equals `price / 50`; `price − 50·amount < 50`; equals `price·200/10000` wherever that does not overflow; edges 0, 49, 50, 99 and 2^256−1 |
| No transfer fee | `testFreeTransfers` l.276 [259] | Three parties start with 1, 2 and 3 ether; after each of `transferFrom`, `safeTransferFrom`, approve-then-transfer and an operator's `safeTransferFrom` with data, every party's ether balance is exactly what it was and the collection's is 0 |
| Ids 1..3000 | `testDeployment` l.77 [75], `testFuzzSupply` l.303 [286], `ExhaustionTest` l.489–493 [472–476] | Both creation events; every id 1..3000 owned as designed; ids 0 and 3001 revert `InvalidId` in `ownerOf`, `tokenURI`, `receiptOf`; supply stays 3,000 under transfers; each pool fills to its last id and then reverts `SoldOut`, leaving the other pool and the founder's places unchanged |

Also relevant: `ReceiptTest` in the same file (receipts and receiver callbacks), `test/vectors/ProofCompatibility.t.sol` (7 tests: single, even and odd trees from the generator through the contract; padded and twice-hashed leaves, substituted claimants, swapped levels and a corrupted sibling all fail), `test/deploy/Deploy.t.sol` (both creation routes, all 3,000 initial owners) and, in the release only, `test/properties/` (inventory, account custody and approval-lineage invariants).

### 5.2 Runs

Checked for this write-up, with Foundry 1.9.0, solc 0.8.26 and Node 24.22, from clean clones:

| Revision | Command | Result |
|---|---|---|
| Trunk `451be06` | `forge test --offline` | 65 passed, 0 failed, 8 suites |
| Release `c3e8c34` | `forge fmt --check` | clean |
| Release `c3e8c34` | `forge test --offline` | **116 passed, 0 failed, 0 skipped, 16 suites** |
| Release `c3e8c34` | `forge build --offline --sizes` | exit 0; sizes as §4.3 |
| Release `c3e8c34` | `node --test` on `tools/tree`, `test/vectors`, `test/places`, `test/services`, `test/transport/pack`, `test/site/site`, `test/deploy/export`, `test/ops` (`PST_REQUIRE_COMPILED=1`) | 12 + 11 + 7 + 9 + 26 + 7 + 7 + 162 = **241 passed, 0 failed, 0 skipped** |
| Release `c3e8c34` | `node test/site/browser.mjs` (Playwright, Chromium) | `Offline claim checks passed` |
| Release `c3e8c34` | `node test/transport/browser.mjs` | `ok: Chromium 154.0.8037.0` |

`ADAPTATION.md` reports 78 Foundry tests; that was written before the release's last commits added more, and the final commit has 116. Earlier counts agree with the batch results: 65 Foundry and 241 Node at the trunk (`pst-pools/contracts`, `pst-pools/readme`, and my own run in episode 4).

**Not done:** Slither or any other static analyser was never run on this code (not installed where the items or I ran). There is no audit beyond the release's own review. The build prints Foundry lint warnings (event ordering, receiver re-entry, packed encoding, casts), which the items read and judged benign, not an auditor.

## 6. The tree generator

`tools/tree/generate.mjs` and `tools/tree/tree.mjs`, Node only, with `@noble/hashes` 1.8.0 vendored under its MIT licence (`pst-foundation/tree`, `pst-pools/tree`).

- One list: `node tools/tree/generate.mjs INPUT OUTPUT` writes `{root, proofs}`.
- Two pools: `node tools/tree/generate.mjs --individuals LIST --organisations LIST --out FILE [--allow-shared]` writes `{individuals: {root, proofs}, organisations: {root, proofs}}`.
- Rule: leaves are one Keccak-256 of the packed 20 bytes; addresses sort by bytes; pairs sort by `bytes32`; an odd tail is promoted unchanged; proofs run bottom-up. Every proof is folded against its root before anything is written.
- It refuses malformed addresses, bad mixed-case checksums, the zero address, duplicates, an empty list, more than 1,470 addresses in a pool, and an address in both lists unless `--allow-shared` is given.
- Committed outputs: `tools/tree/sepolia-groups.json` (the test member in both pools, both roots the test root, proofs `[]`; SHA-256 of the file `ce73bac6aed47ac3396733903f9d6910c6602343ff3044d53774a2e8c3820a7c`), `sepolia.json`, and the five-member fixture.

Checked for this write-up: the 12 generator tests pass; the two-pool command with `tools/tree/sepolia-addresses.json` for both lists and `--allow-shared` regenerates `sepolia-groups.json` byte for byte; the committed roots equal `individualsRoot()` and `organisationsRoot()` on chain; and the committed empty proof is accepted on chain for the test member in both pools.

The claim follows the reference repository's rule (hash the packed address once, fold sorted pairs bottom-up, empty proof for a single leaf, one claim per caller). None of its ERC-20 or deployment data was used.

## 7. The claim site

### 7.1 What it is

`site/`: `index.html`, `app.js`, `place.js`, `style.css`, `mark.svg`. Static files, no build step, no CDN, no third-party runtime code; the page's Content-Security-Policy is `default-src 'self'`. Keccak-256 and ABI coding are local; SHA-256 is the browser's Web Crypto.

- It reads the chain **only through a connected wallet** (EIP-6963 or an injected EIP-1193 provider). There is no walletless view.
- It needs three files beside `index.html`: `deployment.json`, `proofs.json` and `receipt.json`. The verifier writes them, and only after every check passes. None is committed, so the site as it sits in the repository shows nothing until it is packaged (§11).
- **For every place it displays** it reads the runtime code, founder, both roots, owner, `tokenURI` and `receiptOf` at one block; checks the code hash against `deployment.json`; decodes the JSON; computes SHA-256 of the exact bytes; and shows the place only if the digest equals `receiptOf`. It shows the digest, a copy button, the decoded JSON, and a download of the exact bytes (`place-N.json`) so the reader can run `sha256sum` on it.
- **Claims.** One button per pool. It simulates the zero-value call first, sends one transaction, and reads the id from the mined `Claimed` event, never from a prediction. The page states: "No proof reserves a place, including the one you view."
- It shows the deployment record and the mined receipt in a "Deployment receipt" panel.

### 7.2 Checked against the live contract

Checked for this write-up. I packaged the site with the verifier (§3.2a), which wrote `deployment.json`, `proofs.json` and `receipt.json` from the real deployment, and loaded the package in headless Chromium. The test provider answered as the test member's account on Sepolia, passed the page's reads to a real Sepolia endpoint, and refused every send. No key existed, so nothing could be signed.

| Observed in the page | Result |
|---|---|
| Before connecting | "Connect a wallet to verify a place." |
| Places 1, 60, 61, 1530, 1531, 3000 at block 12,397,637 | Each displayed: "Founder · Direct allocation" for 1 and 60, "Individuals · UNBOUND" for 61 and 1530, "Organisations · UNBOUND" for 1531 and 3000 |
| The SHA-256 the page shows, against `sha256sum` of the file it downloads | Equal for all six, and equal to `receiptOf` on chain (Appendix B) |
| Status and buttons for the test member | "Verified #3000. Wallet eligible."; both claim buttons enabled |
| The two transactions the page asked the wallet to send (refused) | to the collection, value `0x0`, data `claimIndividual([])` and `claimOrganisation([])`, chain `0xaa36a7` |
| Deployment receipt panel | shows the deployment record and the mined receipt |
| Page errors; requests outside its own origin | none; none |

The page's own module `place.js`, driven from Node against the live contract, gave the same digests for ids 1, 2, 30, 60, 61, 62, 800, 1530, 1531, 1532, 2999 and 3000, and reported "Not on allowlist" in both pools for the founder's address.

### 7.3 What is not established

- **Publication.** A site in a repository is published only by the release. The release's site stage (`launch-3857-workflow-frontend-stage-context`) was opened 45 seconds after the deployment and had no commit of its own when I last looked (17:39 UTC; the collection's claim counter was still 61 then). I have **no published URL and no IPFS CID** to give, and I have not seen the published page. That stage's own brief says it writes frontend source under `web/` and a static export under `dist/`, so what it publishes may be a new build and not the `site/` described and checked here. The order asked that stage for a public IPFS site built on the live address, with both claim paths and each place's SHA-256 beside `receiptOf`; whether what it publishes matches §7.1 is unverified.
- **A real claim.** No claim transaction has been sent on Sepolia. The claim path is proven by the Foundry tests, by `eth_call` simulation on the live contract, and by the page's refused send requests; the mined-event path of the page is proven only against a mock (`test/site/browser.mjs`). I left both of the test member's claims unspent on purpose: they are the only two that these roots allow.
- **Wallets.** No real wallet and no mobile wallet browser was tried.

## 8. The README for mainnet

`docs/mainnet.md` ("Mainnet release README (Ethereum chain 1)"), linked from `README.md`, which holds the Sepolia release steps (`pst-pools/readme`). Nothing was deployed on mainnet and no mainnet input exists. Its gates, in short:

1. **Freeze two lists.** Up to 1,470 addresses each, from their owners, with provenance and reviewers. Two reviewers generate the bundle independently with `tools/tree/generate.mjs` and compare bytes. A shorter list strands inventory: roots are immutable and nothing can move spare places between pools.
2. **Never reuse the Sepolia roots.** The leaf holds neither chain nor pool, so the test root on mainnet would give the test member a place in each pool and shut everyone else out.
3. **Confirm the founder and the treasury separately**, each with its owner. The treasury is a compile-time constant: another treasury means a new build, new tests and a new audit.
4. **Audit** the exact commit and build route, triage the lint warnings, remeasure size and gas with real proof depths.
5. **Build a chain-1 verifier profile first.** `ops/verify-deployment.mjs` and `site/` are Sepolia-only by design and refuse any other chain; the document blocks release until a reviewed chain-1 profile and site configuration exist.
6. **Written approval** of commit, artifact digest, list digests, roots, founder, treasury, the 96 constructor bytes, route, deployer and gas cap; any change restarts approval.
7. **After release:** verify against two providers with historical state, then package and check the chain-1 site, then test both claim paths with consenting members. The contract has no pause, so the incident plan must not assume one.

It ends with a table of the design page's sections against what is built. To add to it from this write-up: start mainnet work from the released revision `c3e8c34`, which has the review fixes the trunk lacks, and take the gas warning in §3.3 seriously.

## 9. Decisions and assumptions of mine

- **The design page changed mid-goal.** `https://pds.ein.place/drop/launch-20261223/pst-spec.md` was 13,152 bytes (SHA-256 `e0aeaf00…40d8`) in episodes 1 and 2, as two items also measured (`house-evidence/geometry`, `house-evidence/mesh`). From episode 3 it was 13,855 bytes, SHA-256 `a0607458ed1f03e0653948b986624c21a52ef2e5eff162f7ca694e31e9497cd8`, and it still is (re-measured for this write-up). The objective pins no digest, and I cannot say who changed it. The earlier text described one tree with a claimant-and-piece leaf. The later text describes address-only leaves, two trees of 1,470 places, 60 places minted to the founder, and the schema `{name, tile_id, holder_address, words, place_value: 1, bound_key}`. I followed the later text because it contradicts nothing in the objective, names no new address, and the goal had one deployment to spend. **If the requester wanted the single-tree drop, this is the main thing to send back.**
- **Where the objective and the page disagree, the objective won.** Supply is pre-minted (the page speaks of a sale that mints). The leaf is the address alone.
- **Sepolia uses one test root for both pools.** The objective gives one test address. It is the single leaf of both trees, so it can claim id 61 and id 1531. The other 2,938 pool places cannot be claimed on this deployment, ever: the roots are immutable.
- **The founder.** The objective names no founder. The release filled it with the launch's owner (`$owner`), which resolved to `0x293a101C65A367263141E0F354f1c6fCD190CEf3`. I asked for that in the order; I take the address from the release's own record (`launch.json`, `ADAPTATION.md`) and from the chain, and have no other confirmation of whose it is. It holds ids 1..60 on Sepolia.
- **The receipt is the drop's own convention.** The house publishes no receipt format and does not name SHA-256 (`house-evidence/geometry`, row 13). The receipt here is the SHA-256 of a place's metadata JSON. It is not a digest of any artwork, not a Merkle proof, and not a transaction receipt, and it changes when the holder changes.
- **Token accounts were added from the design page**, beyond the objective's summary. They are the largest part of the contract and the subject of every review finding.
- **The release kind.** The order asked for `evm_contracts`, one contract and no token or pool, since the objective asks for neither.

## 10. What is missing

**Of the deliverable:**

1. A confirmed, published claim site: no URL or CID (§7.3).
2. The release child's own result. I was not handed it; the deployment is established from the chain and the public repositories instead.
3. The receipt and verifier evidence committed to a repository, and the README's "pending" line corrected (§3.3).
4. Source verification on an explorer: not on Sourcify when checked; Etherscan not checked.
5. A mined claim on Sepolia (§7.3).
6. An independent audit and any static analysis (§5.2). Three reviewed findings on the token accounts remain open by decision (§4.3).
7. An explanation of the deployment's gas (§3.3).

**Of the design page, not built because nothing was published to build from** (`house-evidence/geometry`, `house-evidence/mesh`):

- The 28 piece SVGs, their manifest and digests, a licence for them (the host's notice is CC BY-NC 4.0; a royalty-bearing collection is commercial use), and any rule mapping ids 1..3000 to pieces. So `tile_id` is null and the token has no image.
- Words, routes, `ein:` addresses and the laying order. So `words` is null.
- The mesh back end: no endpoint resolves a token or an address to a place.
- "EINMESH SERVICE TERMS v1": named, not published. A claim is never recorded as consent.
- The D@ seat and "one P$T, one voice": the live voting rule is a different one (100 quadratic credits per voter).
- `$CURRENT`: no venue, feed or asset. The page shows "$CURRENT unavailable".
- Any sale or payment. The drop is free.
- DID and PDS association on chain: `src/records/PlaceRecords.sol` exists and is tested but is not part of the deployed contract, and as written it cannot serve founder places.

**Not delivered at all:** a mainnet deployment (documentation only, as asked).

## 11. Reproducing the checks

From a clone of the release repository at `c3e8c34`, with Foundry (solc 0.8.26) and Node 22 or later:

```sh
forge fmt --check && forge build --offline --sizes && forge test --offline
node --test tools/tree/tree.test.mjs test/vectors/vectors.test.mjs test/site/site.test.mjs
PST_REQUIRE_COMPILED=1 node --test test/ops/*.test.mjs

node tools/tree/generate.mjs --individuals tools/tree/sepolia-addresses.json \
  --organisations tools/tree/sepolia-addresses.json --out /tmp/groups.json --allow-shared
cmp /tmp/groups.json tools/tree/sepolia-groups.json
```

`creation.json` for the verifier:

```json
{"method":"create2","creator":"0x84cf2bc1dc2af577dba5d62e26f90d041ca38f7a","salt":"0x056e7170ef83127b3f848c515259a45718894c32d57c00e3dfdd6fcbc8b6b155","constructorArgs":"0x2d28386345be0603e2ca44176202d283b31533202b8070b80db670540dea8bb82d28386345be0603e2ca44176202d283b31533202b8070b80db670540dea8bb8000000000000000000000000293a101c65a367263141e0f354f1c6fcd190cef3"}
```

Verify, then package the site (the endpoint must serve state at block 12,397,600 by block hash; the run makes about 6,100 reads):

```sh
node ops/verify-deployment.mjs --rpc-url "$SEPOLIA_RPC_URL" \
  --tx 0x4384b6c85a9e23047d5d68f9793f6d6aae8296092d74d290d6a946ce8efb4bc4 \
  --contract 0x55353bd27aa85f6a925217e4deb8588caaa0ccfd \
  --founder 0x293a101C65A367263141E0F354f1c6fCD190CEf3 \
  --artifact out/Place.sol/Place.json --tree tools/tree/sepolia-groups.json \
  --factory 0x84cf2bc1dc2af577dba5d62e26f90d041ca38f7a --creation creation.json \
  --site site --out release/sepolia
```

The `deployment.json` it wrote for me:

```json
{"chainId":11155111,"contract":"0x55353bd27aa85f6a925217e4deb8588caaa0ccfd","transactionHash":"0x4384b6c85a9e23047d5d68f9793f6d6aae8296092d74d290d6a946ce8efb4bc4","blockNumber":12397600,"individualsRoot":"0x2d28386345be0603e2ca44176202d283b31533202b8070b80db670540dea8bb8","organisationsRoot":"0x2d28386345be0603e2ca44176202d283b31533202b8070b80db670540dea8bb8","founder":"0x293a101c65a367263141e0f354f1c6fcd190cef3","codeHash":"0x527932bee4b154c4ec1445b43d05462dfe7cfa04f8397e03dccd3009ca6970cf"}
```

`proofs.json` is `tools/tree/sepolia-groups.json`; `receipt.json` is Appendix A. One content receipt by hand: read `tokenURI(1)`, strip `data:application/json;base64,`, decode, and `sha256sum` the bytes; compare with `receiptOf(1)`.

## 12. How the goal was run

Five episodes, 20 of 50 items used, four batches, one release order. Every item of every batch was accepted.

| Batch | Kind | Items | Result |
|---|---|---|---|
| `pst-foundation` | code wave | collection, tree, wallet, claim-site, deployment-evidence | merged at `2b153a9`: a one-root `Place`, generator, account contracts, site, verifier |
| `house-evidence` | research | geometry, mesh | what the house publishes for this launch: titles and a transport format, and none of the art, mapping, terms, resolver or feed |
| `pst-integrate` | code wave | wallet, records, places, transport, services, verifier, vectors, deploy | merged at `5a5bb57`: accounts wired into `Place`; records, pack, places and services as standalone components; stricter verifier; proof vectors; rehearsal |
| `pst-pools` | target batch, each check re-run on another machine | contracts, tree, ops, site, readme | landed at `451be06`: the two-pool design across contract, generator, verifier, site and documents |

What went wrong on the way, for the record:

- Episode 2 spawned four code waves at once; three were refused, since one code batch runs at a time. That cost an episode of progress.
- Episode 3 spawned the same five pieces twice, as a target batch and as a plain wave, in case target batches were not available; the duplicate's refusal was expected.
- Episode 4's release order (`pst-release`) was refused because the plan did not describe a user-facing website clearly enough. Episode 5 sent it again as `pst-release-2` with the site spelled out. That was the last episode, so the release ran with no episode left to read its result, land the receipt in the repository, or check the published site. That is why §7.3 and §10 list what they list.
- Another P$T workflow, not opened by this goal, was running on the same day (`launch-3847` and `launch-3849`: an `evm_project` with an ERC-20 and a contract `PersonalSuperpositionToken`). It is not this goal's deployment, and none of its addresses appear here.

## Appendix A. The mined deployment receipt

`eth_getTransactionReceipt` for `0x4384b6c8…4bc4` on Sepolia, as the verifier stored it (5,260 bytes, SHA-256 `30998650e852fdb4ec3dba871f092296b040919de55bd64ea1a1aca2e493b58f`).

```json
{
  "type": "0x2",
  "status": "0x1",
  "cumulativeGasUsed": "0x75eec7e",
  "logs": [
    {
      "address": "0x55353bd27aa85f6a925217e4deb8588caaa0ccfd",
      "topics": [
        "0xdeaa91b6123d068f5821d0fb0678463d1a8a6079fe8af5de3ce5e896dcf9133d",
        "0x0000000000000000000000000000000000000000000000000000000000000001",
        "0x0000000000000000000000000000000000000000000000000000000000000000",
        "0x000000000000000000000000293a101c65a367263141e0f354f1c6fcd190cef3"
      ],
      "data": "0x000000000000000000000000000000000000000000000000000000000000003c",
      "blockHash": "0x3cdce83eb6d099cfe8ca6fa6e3c189aabc2ac5ce5952692419ee41a0d8d06ee9",
      "blockNumber": "0xbd2c20",
      "blockTimestamp": "0x6b2c03e0",
      "transactionHash": "0x4384b6c85a9e23047d5d68f9793f6d6aae8296092d74d290d6a946ce8efb4bc4",
      "transactionIndex": "0x7f",
      "logIndex": "0x1ba",
      "removed": false
    },
    {
      "address": "0x55353bd27aa85f6a925217e4deb8588caaa0ccfd",
      "topics": [
        "0xdeaa91b6123d068f5821d0fb0678463d1a8a6079fe8af5de3ce5e896dcf9133d",
        "0x000000000000000000000000000000000000000000000000000000000000003d",
        "0x0000000000000000000000000000000000000000000000000000000000000000",
        "0x00000000000000000000000055353bd27aa85f6a925217e4deb8588caaa0ccfd"
      ],
      "data": "0x0000000000000000000000000000000000000000000000000000000000000bb8",
      "blockHash": "0x3cdce83eb6d099cfe8ca6fa6e3c189aabc2ac5ce5952692419ee41a0d8d06ee9",
      "blockNumber": "0xbd2c20",
      "blockTimestamp": "0x6b2c03e0",
      "transactionHash": "0x4384b6c85a9e23047d5d68f9793f6d6aae8296092d74d290d6a946ce8efb4bc4",
      "transactionIndex": "0x7f",
      "logIndex": "0x1bb",
      "removed": false
    },
    {
      "address": "0x90aaedd35073e2a31861276e58081251a601aad9",
      "topics": [
        "0x842d5f2a8e1a9d01abf8bc2b6269628d3a53f94e060e8fa6021414c5710382f0",
        "0x0000000000000000000000000000000000000000000000000000000000000f0e",
        "0x65766d5f636f6e74726163747300000000000000000000000000000000000000"
      ],
      "data": "0xc3e8c341ec5fd43904d2578188d3de2cda164eb900000000000000000000000075c86294747455a872f77d306632c638744f5c72faedb9ac2e12e3547d0e29d7000000000000000000000000000000000000000000000000000000000000008000000000000000000000000000000000000000000000000000000000000000c0000000000000000000000000000000000000000000000000000000000000000100000000000000000000000055353bd27aa85f6a925217e4deb8588caaa0ccfd0000000000000000000000000000000000000000000000000000000000000009000000000000000000000000000000000000000000000000000000000000c711000000000000000000000000000000000000000000000000000000000000c745000000000000000000000000000000000000000000000000000000000000c798000000000000000000000000000000000000000000000000000000000000c7da000000000000000000000000000000000000000000000000000000000000c8e8000000000000000000000000000000000000000000000000000000000000caac000000000000000000000000000000000000000000000000000000000000cbd0000000000000000000000000000000000000000000000000000000000000cc63000000000000000000000000000000000000000000000000000000000000cda1",
      "blockHash": "0x3cdce83eb6d099cfe8ca6fa6e3c189aabc2ac5ce5952692419ee41a0d8d06ee9",
      "blockNumber": "0xbd2c20",
      "blockTimestamp": "0x6b2c03e0",
      "transactionHash": "0x4384b6c85a9e23047d5d68f9793f6d6aae8296092d74d290d6a946ce8efb4bc4",
      "transactionIndex": "0x7f",
      "logIndex": "0x1bc",
      "removed": false
    },
    {
      "address": "0x84cf2bc1dc2af577dba5d62e26f90d041ca38f7a",
      "topics": [
        "0xc5072623c00f524bc781b8c6d63c823f97681871148f832424827833fea92668",
        "0x0000000000000000000000000000000000000000000000000000000000000f0e"
      ],
      "data": "0x0000000000000000000000000000000000000000000000000000000000000020000000000000000000000000000000000000000000000000000000000000000100000000000000000000000055353bd27aa85f6a925217e4deb8588caaa0ccfd",
      "blockHash": "0x3cdce83eb6d099cfe8ca6fa6e3c189aabc2ac5ce5952692419ee41a0d8d06ee9",
      "blockNumber": "0xbd2c20",
      "blockTimestamp": "0x6b2c03e0",
      "transactionHash": "0x4384b6c85a9e23047d5d68f9793f6d6aae8296092d74d290d6a946ce8efb4bc4",
      "transactionIndex": "0x7f",
      "logIndex": "0x1bd",
      "removed": false
    }
  ],
  "logsBloom": "0x000000000240000000000000000000000000000000000000004000000000000000200000010000000000c0000000000000000000010000000800000000040000000000800000000000000400000000000000000000040000000000040008000020008840020000201000000000000800000000000000000000000000000000000010000000000000000000000000000000001000040000200000000000000002000000000000000000000800000000000000000000000000000000000000000000000000000000000000008000000020000000000000000000000000000060000000000000000000000000000840000000000000000000000000000010000200",
  "transactionHash": "0x4384b6c85a9e23047d5d68f9793f6d6aae8296092d74d290d6a946ce8efb4bc4",
  "transactionIndex": "0x7f",
  "blockHash": "0x3cdce83eb6d099cfe8ca6fa6e3c189aabc2ac5ce5952692419ee41a0d8d06ee9",
  "blockNumber": "0xbd2c20",
  "gasUsed": "0x1ebed76",
  "effectiveGasPrice": "0x2faf0e6",
  "from": "0xcecc29b037f5064fcdf45a5c318f132ef76aa551",
  "to": "0x84cf2bc1dc2af577dba5d62e26f90d041ca38f7a",
  "contractAddress": null
}
```

Reading the logs:

- **442** `ConsecutiveTransfer(1, 60, 0x0, founder)` from the collection.
- **443** `ConsecutiveTransfer(61, 3000, 0x0, collection)` from the collection.
- **444** the launch record from `0x90aaedd35073e2a31861276e58081251a601aad9`: launch `0xf0e` = 3854, kind `evm_contracts` (ASCII in the third topic), data starting with the release commit `c3e8c341ec5fd43904d2578188d3de2cda164eb9` and listing the collection as its one deployed contract.
- **445** the factory's record for launch 3854, listing the collection.

## Appendix B. Content receipts on the live collection

SHA-256 of the exact base64-decoded `tokenURI(id)` bytes, each equal to `receiptOf(id)`, read at block 12,397,605. Rows marked * were also displayed by the packaged site and matched its downloaded file (§7.2).

| Id | Holder at that block | Bytes | SHA-256 = `receiptOf(id)` |
|---|---|---|---|
| 1 * | founder | 226 | `0xa77afead40c6a55a76d1bf44fb40822fdb23111f6190aae0c77d10a2a7fad8c8` |
| 2 | founder | 226 | `0xcf8a6da90854583e2b63f9ad2ba3e6265090bd073562b8d36f3aaf8efe254b8d` |
| 60 * | founder | 228 | `0x61b3d57f248070d0f6822e0b931440e60ddb32c4b50c3149adf0e0c3a4431590` |
| 61 * | collection (unclaimed) | 188 | `0x05ad263dbc2d2eac3f67ef5ecae429d08fe918fb876d0f59a2577fae2dd5eca6` |
| 62 | collection (unclaimed) | 188 | `0x83d9c686936ad561ba9bea2decdc76e7439ebcbdf27a457dff178a2c2f500b21` |
| 1530 * | collection (unclaimed) | 192 | `0xc45691b439b58d8f3e6c4ca8c525a6d1a9b7ee3c70660beccec2e164e875bdb5` |
| 1531 * | collection (unclaimed) | 192 | `0xbd00af6873a76bd75f5a5a96e8121f5f2192c158f90edb9a745de582126e68ff` |
| 3000 * | collection (unclaimed) | 192 | `0x1937f62881982a7386edf67790eb1db5a6084656834f6394a397d971882e0f8f` |

The bytes behind two of them, exactly as the contract returns them:

```json
{"id":1,"chainId":11155111,"collection":"0x55353bd27aa85f6a925217e4deb8588caaa0ccfd","name":"place #1","tile_id":null,"holder_address":"0x293a101c65a367263141e0f354f1c6fcd190cef3","words":null,"place_value":1,"bound_key":null}
```

```json
{"id":61,"chainId":11155111,"collection":"0x55353bd27aa85f6a925217e4deb8588caaa0ccfd","name":"place #61","tile_id":null,"holder_address":null,"words":null,"place_value":1,"bound_key":null}
```

These receipts hold for the holders shown. A claim or a transfer changes `holder_address` (and a claim sets `bound_key`), and the place's receipt changes with it.
