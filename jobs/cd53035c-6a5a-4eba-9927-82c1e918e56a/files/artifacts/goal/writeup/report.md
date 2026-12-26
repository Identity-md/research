# Personal Superposition Token (P$T) · Sepolia release 3899

**Claims are closed.** The [launch] is parked and the [workflow] is blocked. As of 26 December 2026, this release has **no verified PST address, deployment transaction or receipt, and no published IPFS CID or claim URL**. The treasury address below identifies the only eligible wallet. Never use it as the collection address.

| Deliverable | What is available |
|---|---|
| Foundry collection and tests | [Contract][contract], [tests][tests], [ABI][abi] and [operator guide][guide]. All 42 tests passed. One metadata decision remains open. |
| Sepolia receipt | Missing. Admission stopped the release before a deployment was recorded. |
| Static claim page | The [original site][site] is in the repository. **Use the corrected ten-file edition in this report** for release preparation. It includes the gas fix and stays disabled with the supplied [empty handoff][handoff]. Publication is outstanding. |

**Merged trunk** · [identity-md-launches/goal-3898-build-deploy-sepolia-chainid][trunk] at `3c18b8772930ef2e4bb8db9ecd80141e7c56e6cd`. The [contracts job][job] delivered [launch-3899-workflow-contract-stage-context][candidate] at `f5061498f4861a7af1800ecc34810ff7a7583b09`. I compared `src/PST.sol` across both commits and found identical bytes.

## What stopped deployment

The [launch] records chain `11155111`, status `parked`, `artifactCount = 0`, `artifacts = []` and `deployFailure = null`. The [workflow] has null `handoff`, `frontend`, `validation` and `site`. Only the repository job completed. The final goal notes record one deployment and one website allocated to that workflow, with zero remaining for a replacement order.

> findings: 1 blocking finding(s) never resolved — manifest: PST is owned by the launch factory or by IMD

Of seven admission checks, `findings` failed. Provenance, independent review, bytecode, manifest, protected invariants and economics passed. The [manifest-stage finding][review] describes a constructor revert under an ownership check. It gives neither the actual chain ID inside the failing rehearsal nor the revert bytes. The [manifest] calls `PST()` with no arguments. The constructor checks chain ID and assigns no collection authority.

I reran `testFactoryCreate2DeploymentIsCompleteAndOwnerless` and `testFactoryCreate2DeploymentFailsOffSepolia`. In two additional local checks, zero-value CREATE2 on chain ID 11155111 returned the expected runtime and zero supply. Calls to `owner()`, `admin()`, `getOwner()`, `DEFAULT_ADMIN_ROLE()` and `hasRole(0, account)` for both factory and origin reverted with empty data. On simulated chain ID 1, creation reverted with `WrongChain()` (`0x10dfc033`). These checks found no administrative owner. **The cause of the protected failure remains unknown.**

The release operator needs to replay the protected ownership check on the candidate with chain ID 11155111, capture the CREATE2 result and revert data separately from any role calls, and resolve the recorded finding through admission. Preserve the chain guard and ownerless design. Resume the original workflow if possible. Check for a completed handoff before authorizing any replacement.

Several public releases have similar names. [3847](https://api.imd.fun/launches/daeaebf3-161d-4e82-8045-d0b4c923c68f) includes a launchpad token, [3854](https://api.imd.fun/launches/fb2bc9ff-909c-466c-94f0-989b1de5f22e) uses two roots and a founder, and [3916](https://api.imd.fun/launches/4d7bfcb1-ae7a-480a-a95a-4d3e0e3b1b44) charges a mint fee. Their creation hashes differ from PST. None supplies this receipt or claim page.

## Who can claim

| Binding | Value |
|---|---|
| Network and symbol | Sepolia only, `11155111` · `PST` |
| Public immutable treasury and royalty receiver | `0x4e0fA57Bde726079356537E2F34d671E9F41ADbc` |
| Public immutable Merkle root | `0x2d28386345be0603e2ca44176202d283b31533202b8070b80db670540dea8bb8` |
| Mint | `claim([])` from the treasury, value 0, one claim per address |
| Cap and reachable supply | 28 sequential IDs. **Only ID 1 can ever be minted with this root.** |

I reproduced the root by hashing the packed 20 treasury bytes once with Keccak-256. The [contract] sorts each pair of 32-byte nodes before hashing. The proof grants the next available place in claim order. It reserves no tile. Only the singleton passes with `[]`. Transferring the first token leaves membership true and the claim spent. IDs 2–28 are reachable only with a different tree, exercised in the tests.

`claimed` is a public `mapping(address => bool)`. The nonpayable claim checks replay, cap and proof for `msg.sender`, marks that sender claimed and increments supply before `_safeMint(msg.sender, id)`. A rejecting receiver rolls back both effects. There is no admin, owner role, proxy or pause. ERC-721 transfers have zero tax and the initial claim has zero royalty. [ERC-2981](https://eips.ethereum.org/EIPS/eip-2981) reports a voluntary 2% as `(treasury, salePrice / 50)`, rounding down without multiplication.

**Operator correction.** At `uint256.max` the [guide] gives the correct decimal amount in check 17 but its explanatory hex string has 67 digits. The correct 32-byte result is `0x051eb851eb851eb851eb851eb851eb851eb851eb851eb851eb851eb851eb851e`.

## Metadata decision before launch

The [specification][spec] (§§2 and 7) and [Track B][drop] give five shape names and a 23-label range. The catalogue found 28 identifiers and **zero verified separate word sequences**. The requested one-root test overrides the broader two-tree allocation. Founder mints, smart accounts, mesh services, Drop 002 and mainnet are outside this build.

| Claim ID | `tile_id` | `name` and `tile` | Current `words` |
|---|---|---|---|
| 1 | `aperiodic-01` | Penrose kite | `[]` |
| 2 | `aperiodic-02` | Penrose dart | `[]` |
| 3 | `aperiodic-03` | Pinwheel | `[]` |
| 4 | `aperiodic-04` | ein-monotile | `[]` |
| 5 | `aperiodic-05` | loop-tile | `[]` |
| 6–28 | `eintile-02` through `eintile-24` | The corresponding label | One element equal to that label |

The Base64 JSON has numeric `place_value` and `$PLACE` equal to 1, independent of any launchpad token. `bound_key` is null. `holder_address` follows ownership with [ERC-4906](https://eips.ethereum.org/EIPS/eip-4906) `MetadataUpdate` on holder changes. The word arrays are fixed in code.

**The only claim yields a Penrose kite with empty words.** No requester approval of this convention appears in the supplied record. Before deployment, obtain explicit approval of both rules above or incorporate an authoritative `tile_id` to `words` mapping for all 28 pieces. If the mapping changes, compare every decoded URI with it, update the site disclosure and tests, rebuild the hashes and repeat review. A later site edit cannot fill the on-chain field.

## Verification and cost

On the [merged trunk][trunk], I ran `forge build --offline --sizes`, `forge fmt --check`, `forge test --offline` and a second run with `--fuzz-seed 0xbeef51 --fuzz-runs 2000`. Both runs passed 42/42 across nine suites with zero skips. The two site and operator ABI exports matched `forge inspect src/PST.sol:PST abi --json`. Slither reported zero High and one Medium, the padded Base64 length calculation at `Base64.sol:55`, which rounds up to groups of three before multiplying by four.

| Required behavior | Passing tests under [test/][tests] |
|---|---|
| Singleton and payment rejection | `PST.t.sol` · `testSingletonFreeClaim`, `testNonpayable` |
| Sorted proofs, claim order and eligible 29th rejection | `PST.t.sol` · `testProofOrderAndWrongAccount`, `testAllTilesInClaimOrderAndCap`. `PSTLaunch.t.sol` · `testUnevenThreeLeafTree`, `testFuzzUnevenTreeProofs` |
| Rejection, callback replay and retry | `PST.t.sol` · `testRejectRollbackThenRetryWithCallbackReplay` |
| Replay after transfer and zero tax | `PST.t.sol` · `testUntaxedTransferRefreshAndReplay`. `PSTLifecycle.t.sol` · `testFuzzRoyaltyRemainderAndUntaxedRoundTrip` |
| Royalty at 0, 49, 50 and maximum uint256 | `PST.t.sol` · `testRoyaltyEdges`, `testFuzzRoyalty` |

Solc 0.8.26, Cancun, optimizer 200, no metadata hash or CBOR. The first two hashes match the [launch] attestation. The last is the expected code hash after filling the four immutable references.

| PST bytecode | Bytes | Keccak-256 |
|---|---:|---|
| Creation | 7,719 | `0xa67c0892fc850a926c7c8a56dbce53d48ec8cdf41ec6d0cd3bac61a3bc1922ee` |
| Compiler runtime | 7,104 | `0xe04d4f5dec062f8790d9720dd27fd515ee1f16c789273c0f20b1ad88610bea90` |
| Populated runtime | 7,104 | `0x9f45a92f67522650642093662f465ac25454d99b82fe333947467e02e299d9d9` |

**Read-only Sepolia simulation.** At [block 12,418,644](https://sepolia.etherscan.io/block/12418644) via [PublicNode][rpc], I used `eth_simulateV1` with the populated runtime, empty storage and a simulated 1 ETH member balance. `claim([])` and `tokenURI(1)` both succeeded, confirming the first row above. The simulated claim used 460,162 gas. `eth_estimateGas` returned 464,981 for the claim and 11,736,637 for direct creation. These are historical estimates. No transaction was signed or broadcast.

The actual treasury held 0 wei, had nonce 0 and empty code at block 12,418,487 in the release record and again at [12,418,703](https://sepolia.etherscan.io/block/12418703) in my [RPC][rpc] check. A self-paid claim needs Sepolia test ETH. Recheck balance, receiver compatibility and current fees before claiming. Preserve the one claim during verification.

## Static page and release sequence

The original [gas check][gas] used a 150,000 gas fallback. At a fixture price of 1 gwei, 200,000 gas worth of funds incorrectly enabled claiming after a timeout. The successful estimate of 464,981 correctly produced `no-gas`. A timeout on the second check prompted one wallet send in the original harness.

**The edition below removes the fallback.** A rejected, malformed or stalled estimate returns a retry state without signing. A specific insufficient-funds response stays `no-gas`. Both timeout scenarios now produced `read-error`, “Check again” and zero send requests. I ran the original 39 site tests and four new cases. All 43 passed on the corrected files. Headless Chromium at 320, 390 and 1440 px passed the disabled, timeout, retry, insufficient balance and simulated confirmation flows without horizontal overflow. At 390 px the disabled button ended 410 px from the top. These checks used a simulated wallet and intercepted gateway paths. Real-wallet and live-gateway validation remain open.

1. Resolve admission and the words decision. Only the authorized deployer should create `src/PST.sol:PST` on Sepolia with zero value and no constructor arguments.
2. Record the success receipt, transaction hash, block, PST address and explorer links. For direct creation use the [19 checks][guide]. For factory creation use the verified creation event or trace for the child address and initcode. The outer transaction targets the factory. Verify the populated runtime, symbol, treasury, root, cap, interfaces, maximum royalty, `isAllowed(treasury, []) = true` and initial `claimed(treasury) = false`, `totalSupply() = 0`.
3. In the extracted `pst-site/deployment.json` keep `chainId` at 11155111. Fill `address`, `deployTx` and numeric `deployBlock` together from that receipt. The page checks code presence and getters through the wallet. It does not independently authenticate the receipt. Rerun the tests after configuration.
4. The publisher can then use `ipfs add --recursive --cid-version=1 pst-site`, [pin the directory](https://docs.ipfs.tech/how-to/pin-files/) and verify the root CID through a public gateway. Match its handoff, ABI and relative assets to the tested directory, then record the working URL and CID. After verification, only the eligible holder should decide when to submit the zero-value claim. Check the successful mint `Transfer` from zero to that holder for ID 1.

## Evidence trail

All five accepted results matched the supplied SHA-256 digests. The first wave [06b9ceed][first] adapted [launch 419][proof] for packed leaves and sorted pairs and [launch 3253][interfaces] for interface composition.

| Result | Contribution |
|---|---|
| `b01-collection` · `pst-core/collection` | Foundry project and first 13 tests |
| `b02-catalogue` · `pst-words/catalogue` | Genesis concordance and unresolved vocabulary |
| `b03-claim-site` · `pst-release-kit/claim-site` | Original static page, 39 tests and local browser rehearsal |
| `b03-operator-kit` · `pst-release-kit/operator-kit` | ABI, 29 additional tests, bytecode checks and local deployment rehearsal |
| `b04-launch-3899` · `pst-release-record/launch-3899` | Admission record, candidate comparison, independent 42-test run and treasury reads |

[launch]: https://api.imd.fun/launches/e6defc49-d1df-4c37-85f2-d5372f2970f9
[workflow]: https://api.imd.fun/workflows/98e0958d-f640-4a37-ad04-ea9c2b6cca14
[job]: https://api.imd.fun/jobs/f35ce696-0d56-404a-b731-41dd0524c6fa/result
[review]: https://explorer.imd.fun/jobs/f35ce696-0d56-404a-b731-41dd0524c6fa
[trunk]: https://github.com/identity-md-launches/goal-3898-build-deploy-sepolia-chainid/tree/3c18b8772930ef2e4bb8db9ecd80141e7c56e6cd
[first]: https://github.com/identity-md-launches/goal-3898-build-deploy-sepolia-chainid/tree/06b9ceedfeb0ee53ded3c8fc5457371d7788f810
[contract]: https://github.com/identity-md-launches/goal-3898-build-deploy-sepolia-chainid/blob/3c18b8772930ef2e4bb8db9ecd80141e7c56e6cd/src/PST.sol
[tests]: https://github.com/identity-md-launches/goal-3898-build-deploy-sepolia-chainid/tree/3c18b8772930ef2e4bb8db9ecd80141e7c56e6cd/test
[abi]: https://github.com/identity-md-launches/goal-3898-build-deploy-sepolia-chainid/blob/3c18b8772930ef2e4bb8db9ecd80141e7c56e6cd/docs/abi/PST.json
[guide]: https://github.com/identity-md-launches/goal-3898-build-deploy-sepolia-chainid/blob/3c18b8772930ef2e4bb8db9ecd80141e7c56e6cd/docs/DEPLOY.md
[site]: https://github.com/identity-md-launches/goal-3898-build-deploy-sepolia-chainid/tree/3c18b8772930ef2e4bb8db9ecd80141e7c56e6cd/site
[handoff]: https://raw.githubusercontent.com/identity-md-launches/goal-3898-build-deploy-sepolia-chainid/3c18b8772930ef2e4bb8db9ecd80141e7c56e6cd/site/deployment.json
[gas]: https://github.com/identity-md-launches/goal-3898-build-deploy-sepolia-chainid/blob/3c18b8772930ef2e4bb8db9ecd80141e7c56e6cd/site/js/claim.js#L213-L224
[candidate]: https://github.com/identity-md-launches/launch-3899-workflow-contract-stage-context/tree/f5061498f4861a7af1800ecc34810ff7a7583b09
[manifest]: https://github.com/identity-md-launches/launch-3899-workflow-contract-stage-context/blob/f5061498f4861a7af1800ecc34810ff7a7583b09/launch.json
[spec]: https://pds.ein.place/drop/launch-20261223/pst-spec.md
[drop]: https://pds.ein.place/drop/launch-20261223/
[rpc]: https://ethereum-sepolia-rpc.publicnode.com
[proof]: https://github.com/identity-md-launches/launch-419-allowlist-claim-small-value-free/blob/c0286a925a195f5bde553cfced65bb854e0ce7d9/src/AllowlistClaim.sol#L32-L50
[interfaces]: https://github.com/identity-md-launches/launch-3253-launch-gods-imd-contracts/blob/6dafb45957cf779b3c9bcd23d0adaeccb1486961/src/GodsOfIMDInhabitants.sol#L44

## Corrected claim page · offline edition

Save this Markdown as `report.md`. The following command verifies and extracts the complete site to a new `pst-site` directory. The ABI is compact JSON. Only `js/config.js` and `js/claim.js` change behavior from the pinned source. No package install is needed. The checksum covers the disabled edition before configuration.

```sh
python3 -B - <<'PY'
from pathlib import Path
import hashlib, re
doc = Path('report.md').read_text(encoding='utf-8')
files = re.findall(r'^#### `site/([^`]+)`\n\n```\w+\n(.*?)^```$', doc, re.M | re.S)
blob = b''.join(k.encode()+b'\0'+v.encode()+b'\0' for k,v in sorted(files))
if len(files) != 10 or hashlib.sha256(blob).hexdigest() != '993602b5ec2c18e1b6c5d73b65110bc3a7b9f88f3b4305896d9556f61baed0ab':
    raise SystemExit('Check the source blocks')
out = Path('pst-site')
out.mkdir()
for name, text in files:
    dest = out / name
    dest.parent.mkdir(exist_ok=True)
    dest.write_bytes(text.encode())
PY
```

To check this edition using the pinned repository in `trunk/`, run in a fresh workspace with Node 22.7 or later. The test copy stays separate from the publication directory.

```sh
cp -R pst-site check-site
cp -R trunk/site/test check-site/test
sed -n '/^```js gas-tests$/,/^```$/{ /^```/!p; }' report.md >> check-site/test/states.test.js
node --test check-site/test/*.test.js
```

<details>
<summary>Four regression tests and all ten static files</summary>

### Additional tests

```js gas-tests

test('gas estimate timeout on connect requires a retry, then checks the live cost', async () => {
  const p = await connected({ balance: 200000n * 10n**9n,
    failures: { eth_estimateGas: rpcError(-32000, 'request timed out') } });
  shows(p, 'read-error', /Could not read/, true);
  assert.equal(p.view().button.action, 'refresh');
  delete p.wallet.failures.eth_estimateGas;
  const request = p.wallet.request.bind(p.wallet);
  p.wallet.request = q => q.method === 'eth_estimateGas' ? Promise.resolve('0x71855') : request(q);
  await p.click();
  shows(p, 'no-gas', /need Sepolia ETH/, true);
  p.wallet.balance = 464981n * 10n**9n;
  await p.click();
  shows(p, 'eligible', /can claim/, true);
});

test('a failed second quote stops before signing, even for a funded member', async () => {
  const p = await connected();
  shows(p, 'eligible', /can claim/, true);
  p.wallet.failures.eth_estimateGas = rpcError(-32000, 'request timed out');
  await p.click();
  shows(p, 'read-error', /Could not read/, true);
  assert.equal(p.view().button.action, 'refresh');
  await p.controller.act('claim');
  assert.equal(p.wallet.count('eth_sendTransaction'), 0);
  p.wallet.failures.eth_estimateGas = rpcError(-32000, 'insufficient funds');
  await p.click();
  shows(p, 'no-gas', /need Sepolia ETH/, true);
});

test('no malformed quote can enable a claim', async () => {
  for (const bad of [null, '', '0x0', '0x1', '0xNaN', true]) {
    const p = await connected();
    const request = p.wallet.request.bind(p.wallet);
    p.wallet.request = q => q.method === 'eth_estimateGas' ? Promise.resolve(bad) : request(q);
    await p.click();
    shows(p, 'read-error', /Could not read/, true);
  }
});

test('an estimate that never settles leaves a retry button', async () => {
  const p = await connected();
  p.wallet.before.eth_estimateGas = () => new Promise(() => {});
  await p.click();
  shows(p, 'read-error', /Could not read/, true);
  assert.equal(p.view().button.action, 'refresh');
});
```

#### `site/abi/PST.json`

```json
[{"type":"constructor","inputs":[],"stateMutability":"nonpayable"},{"type":"function","name":"MAX_SUPPLY","inputs":[],"outputs":[{"name":"","type":"uint256","internalType":"uint256"}],"stateMutability":"view"},{"type":"function","name":"approve","inputs":[{"name":"to","type":"address","internalType":"address"},{"name":"tokenId","type":"uint256","internalType":"uint256"}],"outputs":[],"stateMutability":"nonpayable"},{"type":"function","name":"balanceOf","inputs":[{"name":"owner","type":"address","internalType":"address"}],"outputs":[{"name":"","type":"uint256","internalType":"uint256"}],"stateMutability":"view"},{"type":"function","name":"claim","inputs":[{"name":"proof","type":"bytes32[]","internalType":"bytes32[]"}],"outputs":[],"stateMutability":"nonpayable"},{"type":"function","name":"claimed","inputs":[{"name":"","type":"address","internalType":"address"}],"outputs":[{"name":"","type":"bool","internalType":"bool"}],"stateMutability":"view"},{"type":"function","name":"getApproved","inputs":[{"name":"tokenId","type":"uint256","internalType":"uint256"}],"outputs":[{"name":"","type":"address","internalType":"address"}],"stateMutability":"view"},{"type":"function","name":"isAllowed","inputs":[{"name":"account","type":"address","internalType":"address"},{"name":"proof","type":"bytes32[]","internalType":"bytes32[]"}],"outputs":[{"name":"","type":"bool","internalType":"bool"}],"stateMutability":"view"},{"type":"function","name":"isApprovedForAll","inputs":[{"name":"owner","type":"address","internalType":"address"},{"name":"operator","type":"address","internalType":"address"}],"outputs":[{"name":"","type":"bool","internalType":"bool"}],"stateMutability":"view"},{"type":"function","name":"merkleRoot","inputs":[],"outputs":[{"name":"","type":"bytes32","internalType":"bytes32"}],"stateMutability":"view"},{"type":"function","name":"name","inputs":[],"outputs":[{"name":"","type":"string","internalType":"string"}],"stateMutability":"view"},{"type":"function","name":"ownerOf","inputs":[{"name":"tokenId","type":"uint256","internalType":"uint256"}],"outputs":[{"name":"","type":"address","internalType":"address"}],"stateMutability":"view"},{"type":"function","name":"royaltyInfo","inputs":[{"name":"","type":"uint256","internalType":"uint256"},{"name":"salePrice","type":"uint256","internalType":"uint256"}],"outputs":[{"name":"","type":"address","internalType":"address"},{"name":"","type":"uint256","internalType":"uint256"}],"stateMutability":"view"},{"type":"function","name":"safeTransferFrom","inputs":[{"name":"from","type":"address","internalType":"address"},{"name":"to","type":"address","internalType":"address"},{"name":"tokenId","type":"uint256","internalType":"uint256"}],"outputs":[],"stateMutability":"nonpayable"},{"type":"function","name":"safeTransferFrom","inputs":[{"name":"from","type":"address","internalType":"address"},{"name":"to","type":"address","internalType":"address"},{"name":"tokenId","type":"uint256","internalType":"uint256"},{"name":"data","type":"bytes","internalType":"bytes"}],"outputs":[],"stateMutability":"nonpayable"},{"type":"function","name":"setApprovalForAll","inputs":[{"name":"operator","type":"address","internalType":"address"},{"name":"approved","type":"bool","internalType":"bool"}],"outputs":[],"stateMutability":"nonpayable"},{"type":"function","name":"supportsInterface","inputs":[{"name":"id","type":"bytes4","internalType":"bytes4"}],"outputs":[{"name":"","type":"bool","internalType":"bool"}],"stateMutability":"view"},{"type":"function","name":"symbol","inputs":[],"outputs":[{"name":"","type":"string","internalType":"string"}],"stateMutability":"view"},{"type":"function","name":"tokenURI","inputs":[{"name":"id","type":"uint256","internalType":"uint256"}],"outputs":[{"name":"","type":"string","internalType":"string"}],"stateMutability":"view"},{"type":"function","name":"totalSupply","inputs":[],"outputs":[{"name":"","type":"uint256","internalType":"uint256"}],"stateMutability":"view"},{"type":"function","name":"transferFrom","inputs":[{"name":"from","type":"address","internalType":"address"},{"name":"to","type":"address","internalType":"address"},{"name":"tokenId","type":"uint256","internalType":"uint256"}],"outputs":[],"stateMutability":"nonpayable"},{"type":"function","name":"treasury","inputs":[],"outputs":[{"name":"","type":"address","internalType":"address"}],"stateMutability":"view"},{"type":"event","name":"Approval","inputs":[{"name":"owner","type":"address","indexed":true,"internalType":"address"},{"name":"approved","type":"address","indexed":true,"internalType":"address"},{"name":"tokenId","type":"uint256","indexed":true,"internalType":"uint256"}],"anonymous":false},{"type":"event","name":"ApprovalForAll","inputs":[{"name":"owner","type":"address","indexed":true,"internalType":"address"},{"name":"operator","type":"address","indexed":true,"internalType":"address"},{"name":"approved","type":"bool","indexed":false,"internalType":"bool"}],"anonymous":false},{"type":"event","name":"BatchMetadataUpdate","inputs":[{"name":"_fromTokenId","type":"uint256","indexed":false,"internalType":"uint256"},{"name":"_toTokenId","type":"uint256","indexed":false,"internalType":"uint256"}],"anonymous":false},{"type":"event","name":"MetadataUpdate","inputs":[{"name":"_tokenId","type":"uint256","indexed":false,"internalType":"uint256"}],"anonymous":false},{"type":"event","name":"Transfer","inputs":[{"name":"from","type":"address","indexed":true,"internalType":"address"},{"name":"to","type":"address","indexed":true,"internalType":"address"},{"name":"tokenId","type":"uint256","indexed":true,"internalType":"uint256"}],"anonymous":false},{"type":"error","name":"AlreadyClaimed","inputs":[]},{"type":"error","name":"ERC721IncorrectOwner","inputs":[{"name":"sender","type":"address","internalType":"address"},{"name":"tokenId","type":"uint256","internalType":"uint256"},{"name":"owner","type":"address","internalType":"address"}]},{"type":"error","name":"ERC721InsufficientApproval","inputs":[{"name":"operator","type":"address","internalType":"address"},{"name":"tokenId","type":"uint256","internalType":"uint256"}]},{"type":"error","name":"ERC721InvalidApprover","inputs":[{"name":"approver","type":"address","internalType":"address"}]},{"type":"error","name":"ERC721InvalidOperator","inputs":[{"name":"operator","type":"address","internalType":"address"}]},{"type":"error","name":"ERC721InvalidOwner","inputs":[{"name":"owner","type":"address","internalType":"address"}]},{"type":"error","name":"ERC721InvalidReceiver","inputs":[{"name":"receiver","type":"address","internalType":"address"}]},{"type":"error","name":"ERC721InvalidSender","inputs":[{"name":"sender","type":"address","internalType":"address"}]},{"type":"error","name":"ERC721NonexistentToken","inputs":[{"name":"tokenId","type":"uint256","internalType":"uint256"}]},{"type":"error","name":"InvalidProof","inputs":[]},{"type":"error","name":"SoldOut","inputs":[]},{"type":"error","name":"StringsInsufficientHexLength","inputs":[{"name":"value","type":"uint256","internalType":"uint256"},{"name":"length","type":"uint256","internalType":"uint256"}]},{"type":"error","name":"WrongChain","inputs":[]}]
```

#### `site/deployment.json`

```json
{
  "chainId": 11155111,
  "address": null,
  "deployTx": null,
  "deployBlock": null
}
```

#### `site/icon.svg`

```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="-20 -56 302 302"><path fill="#3b4cca" d="M0 95 131 0l31 95-31 95z"/><path fill="#e85d2a" d="m262 95-131-95 31 95-31 95z"/></svg>
```

#### `site/index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta http-equiv="Content-Security-Policy" content="default-src 'none'; script-src 'self'; style-src 'self'; img-src 'self'; connect-src 'self'; base-uri 'none'; form-action 'none'">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="referrer" content="no-referrer">
<title>Claim a Personal Superposition Token (P$T) on Sepolia</title>
<meta name="description" content="Free allowlist claim for the Personal Superposition Token on the Sepolia testnet.">
<link rel="icon" href="./icon.svg" type="image/svg+xml">
<link rel="stylesheet" href="./style.css">
<script type="module" src="./js/app.js"></script>
</head>
<body>
<header class="bar">
  <span class="brand">P$T</span>
  <span class="net">Sepolia testnet</span>
</header>

<main>
  <div class="top">
    <div class="intro">
      <h1>Claim a Personal Superposition Token</h1>
      <p class="lede">One free claim per allowlisted address, plus gas.</p>
    </div>

    <section class="claim" id="claim" data-tone="busy" aria-label="Claim">
      <div role="status">
        <h2 id="status-title">Loading</h2>
        <p id="status-body">Reading the deployment details.</p>
      </div>
      <button id="action" type="button" disabled>Loading…</button>
      <noscript><p>This page needs JavaScript to talk to your wallet.</p></noscript>
      <dl id="metadata" class="rows" hidden></dl>
      <dl id="facts" class="rows" hidden></dl>
      <ul id="links" class="links" hidden></ul>
    </section>

    <figure class="tiles">
      <svg viewBox="-3 -3 268 196" role="img" aria-label="A Penrose kite and dart joined into a rhombus">
        <path class="kite" d="M0 95 131 0l31 95-31 95z"/>
        <path class="dart" d="m262 95-131-95 31 95-31 95z"/>
      </svg>
      <figcaption>Penrose kite and dart, the first two pieces of the line. Tokens carry text metadata and no image.</figcaption>
    </figure>
  </div>

  <section>
    <h2>What you are claiming</h2>
    <dl class="terms">
      <div><dt>One available place</dt><dd>A claim takes the next place in claim order. No tile is reserved for any address.</dd></div>
      <div><dt>One mint on this deployment</dt><dd>The test allowlist holds a single address, so only the first piece can be minted here. The other 27 are out of reach.</dd></div>
      <div><dt>Free, plus gas</dt><dd>Each allowlisted address can claim once. The claim costs 0 ETH, and you pay the network fee in Sepolia test ETH.</dd></div>
      <div><dt>$PLACE = 1</dt><dd>The same flat value on every piece. It is not tied to any launchpad token.</dd></div>
      <div><dt>2% marketplace royalty</dt><dd>Voluntary, and paid only through marketplaces that honour it. There is no tax on transfers and no royalty on the claim.</dd></div>
      <div><dt>Words</dt><dd>Shape pieces carry empty words. Eintile pieces carry their published label alone. No expanded words have been verified.</dd></div>
    </dl>
  </section>

  <section>
    <h2>The line, in claim order</h2>
    <p>Five aperiodic shapes come first, then 23 eintile words.</p>
    <ol class="line">
      <li>Penrose kite</li><li>Penrose dart</li><li>Pinwheel</li><li>ein-monotile</li><li>loop-tile</li>
      <li>eintile-02</li><li>eintile-03</li><li>eintile-04</li><li>eintile-05</li><li>eintile-06</li><li>eintile-07</li>
      <li>eintile-08</li><li>eintile-09</li><li>eintile-10</li><li>eintile-11</li><li>eintile-12</li><li>eintile-13</li>
      <li>eintile-14</li><li>eintile-15</li><li>eintile-16</li><li>eintile-17</li><li>eintile-18</li><li>eintile-19</li>
      <li>eintile-20</li><li>eintile-21</li><li>eintile-22</li><li>eintile-23</li><li>eintile-24</li>
    </ol>
  </section>

  <section>
    <h2>What the page checks</h2>
    <p>Claiming stays off unless the contract reports these values.</p>
    <dl class="rows">
      <div><dt>Treasury and royalty receiver</dt><dd>0x4e0fA57Bde726079356537E2F34d671E9F41ADbc</dd></div>
      <div><dt>Allowlist root</dt><dd>0x2d28386345be0603e2ca44176202d283b31533202b8070b80db670540dea8bb8</dd></div>
      <div><dt>Maximum supply</dt><dd>28</dd></div>
      <div><dt>Network</dt><dd>Sepolia, chain 11155111</dd></div>
    </dl>
    <p><a href="./abi/PST.json">Contract ABI</a> · <a href="./deployment.json">Deployment details</a></p>
  </section>
</main>
</body>
</html>
```

#### `site/js/app.js`

```js
import { parseDeployment } from './config.js';
import { ClaimController } from './claim.js';
import { describe } from './view.js';

function fillRows(document, list, pairs) {
  list.replaceChildren(...pairs.map(([term, value]) => {
    const row = document.createElement('div');
    const dt = document.createElement('dt');
    const dd = document.createElement('dd');
    dt.textContent = term;
    dd.textContent = value;
    row.append(dt, dd);
    return row;
  }));
  list.hidden = pairs.length === 0;
}

function render(document, view) {
  const $ = (id) => document.getElementById(id);
  $('claim').dataset.tone = view.tone;
  // Rewriting unchanged text would make screen readers repeat it.
  for (const [id, text] of [['status-title', view.title], ['status-body', view.body]]) {
    if ($(id).textContent !== text) $(id).textContent = text;
  }
  const button = $('action');
  button.textContent = view.button.label;
  button.disabled = view.button.action === null;
  button.dataset.action = view.button.action ?? '';
  fillRows(document, $('metadata'), view.metadata);
  fillRows(document, $('facts'), view.facts);
  $('links').replaceChildren(...view.links.map(({ label, href }) => {
    const li = document.createElement('li');
    const a = document.createElement('a');
    a.textContent = label;
    a.href = href;
    a.target = '_blank';
    a.rel = 'noopener noreferrer';
    li.append(a);
    return li;
  }));
  $('links').hidden = view.links.length === 0;
}

export async function start(window) {
  const { document } = window;
  let deployment;
  try {
    const response = await window.fetch('./deployment.json', { cache: 'no-store' });
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    deployment = parseDeployment(await response.json());
  } catch {
    deployment = { error: 'deployment.json could not be read.' };
  }

  const controller = new ClaimController({
    deployment,
    onChange: (state) => render(document, describe(state, deployment)),
  });
  document.getElementById('action').addEventListener('click', (event) => {
    controller.act(event.currentTarget.dataset.action);
  });

  if (!deployment.address) return;
  if (window.ethereum) {
    controller.setProvider(window.ethereum);
    return;
  }
  // Some wallets arrive late or only announce themselves (EIP-6963). The first one is used.
  window.addEventListener('ethereum#initialized', () => window.ethereum && controller.setProvider(window.ethereum));
  window.addEventListener('eip6963:announceProvider', (event) => {
    if (event.detail?.provider) controller.setProvider(event.detail.provider);
  });
  window.dispatchEvent(new window.Event('eip6963:requestProvider'));
}

if (typeof window !== 'undefined') start(window);
```

#### `site/js/claim.js`

```js
import { CHAIN_HEX, CHAIN_ID, MAX_SUPPLY, MERKLE_ROOT, TREASURY } from './config.js';
import {
  BadAnswer, decode, encode, isNoFunds, isRevert, isUserRejection, mintedTokenId, parseTokenURI, revertName,
} from './codec.js';

const wait = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

// Which states each button action may start from.
const ALLOWED = {
  connect: ['disconnected'],
  switchChain: ['wrong-network'],
  claim: ['eligible', 'rejected'],
  keepWatching: ['pending'],
  readMetadata: ['confirmed'],
  refresh: [
    'mismatch', 'not-allowlisted', 'claimed', 'exhausted', 'in-flight', 'would-revert', 'no-gas',
    'read-error', 'send-failed', 'reverted',
  ],
};

// Holds one state object at a time and reports each change to onChange.
//
// `run` numbers each piece of work. Resetting or starting again raises it, and
// work that finds a newer number after an await stops without touching the state.
export class ClaimController {
  constructor({ deployment, provider = null, onChange = () => {}, sleep = wait, pollMs = 4000, maxPolls = 45 }) {
    Object.assign(this, { deployment, onChange, sleep, pollMs, maxPolls });
    this.provider = null;
    this.connected = false;
    this.account = null;
    this.chain = null;
    this.run = 0;
    if (deployment.error) this.set({ kind: 'config-error', detail: deployment.error });
    else if (deployment.address === null) this.set({ kind: 'not-deployed' });
    else this.set({ kind: 'no-wallet' });
    if (provider) this.setProvider(provider);
  }

  // Without a usable deployment the wallet is never touched.
  setProvider(provider) {
    if (this.state.kind !== 'no-wallet') return;
    this.provider = provider;
    provider.on?.('accountsChanged', (accounts) => this.accountsChanged(accounts));
    provider.on?.('chainChanged', (chainId) => this.chainChanged(chainId));
    this.set({ kind: 'disconnected' });
  }

  set(state) {
    this.state = { account: this.account, chain: this.chain, ...state };
    this.onChange(this.state);
  }

  request(method, params = []) {
    return this.provider.request({ method, params });
  }

  call(data, from) {
    const tx = { to: this.deployment.address, data };
    if (from) Object.assign(tx, { from, value: '0x0' });
    return this.request('eth_call', [tx, 'latest']);
  }

  reset() {
    this.run++;
    this.account = null;
    this.chain = null;
  }

  // Before the user connects there is no state to clear, and connecting itself
  // makes some wallets send these events. connect() reads both values afterwards.
  accountsChanged(accounts) {
    if (!this.connected) return undefined;
    const next = accounts?.[0]?.toLowerCase() ?? null;
    if (next !== null && next === this.account) return undefined;
    this.reset();
    if (next !== null) return this.refresh();
    this.connected = false;
    this.set({ kind: 'disconnected' });
    return undefined;
  }

  chainChanged(chainId) {
    if (!this.connected || Number(chainId) === this.chain) return undefined;
    this.reset();
    return this.refresh();
  }

  // The single entry point for the page's button.
  act(action) {
    return ALLOWED[action]?.includes(this.state.kind) ? this[action]() : undefined;
  }

  async connect() {
    const run = ++this.run;
    this.set({ kind: 'connecting' });
    try {
      await this.request('eth_requestAccounts');
    } catch (error) {
      if (run !== this.run) return;
      const note = isUserRejection(error) ? 'declined' : error?.code === -32002 ? 'open' : 'failed';
      this.set({ kind: 'disconnected', note });
      return;
    }
    if (run !== this.run) return;
    this.connected = true;
    await this.refresh();
  }

  async switchChain() {
    const run = ++this.run;
    this.set({ kind: 'switching' });
    try {
      await this.request('wallet_switchEthereumChain', [{ chainId: CHAIN_HEX }]);
    } catch (error) {
      if (run !== this.run) return;
      this.set({ kind: 'wrong-network', note: isUserRejection(error) ? 'declined' : 'failed' });
      return;
    }
    if (run === this.run) await this.refresh();
  }

  async refresh() {
    const run = ++this.run;
    this.set({ kind: 'checking' });
    const next = await this.safeInspect(run);
    if (run === this.run) this.set(next);
  }

  async safeInspect(run) {
    try {
      return await this.inspect(run);
    } catch {
      return { kind: 'read-error' };
    }
  }

  async identity() {
    const [accounts, chainId] = await Promise.all([this.request('eth_accounts'), this.request('eth_chainId')]);
    return { account: accounts?.[0]?.toLowerCase() ?? null, chain: Number(chainId) };
  }

  // Every check, in order. Ends in 'eligible' only when a claim would go through now.
  async inspect(run) {
    const { account, chain } = await this.identity();
    if (run !== this.run) return null;
    this.account = account;
    this.chain = chain;
    if (account === null) {
      this.connected = false;
      return { kind: 'disconnected' };
    }
    if (chain !== CHAIN_ID) return { kind: 'wrong-network' };

    const mismatch = await this.contractMismatch();
    if (mismatch) return { kind: 'mismatch', detail: mismatch };

    let claimed, supply, allowed;
    try {
      const answers = await Promise.all([
        this.call(encode.claimed(account)),
        this.call(encode.read('totalSupply')),
        this.call(encode.isAllowed(account)),
      ]);
      claimed = decode.bool(answers[0]);
      supply = decode.uint(answers[1]);
      allowed = decode.bool(answers[2]);
    } catch (error) {
      if (error instanceof BadAnswer || isRevert(error)) return { kind: 'mismatch', detail: 'the claim checks' };
      throw error;
    }
    if (claimed) return { kind: 'claimed', supply };
    if (supply !== 0n) return { kind: 'exhausted', supply, allowed };
    if (!allowed) return { kind: 'not-allowlisted', supply };

    // A claim already sent from this account, perhaps before a reload, does not
    // show in claimed() yet. An unconfirmed nonce is the sign of it.
    const [latest, pending] = await Promise.all([
      this.request('eth_getTransactionCount', [account, 'latest']),
      this.request('eth_getTransactionCount', [account, 'pending']),
    ]);
    if (BigInt(pending) > BigInt(latest)) return { kind: 'in-flight', supply };

    try {
      await this.call(encode.claim(), account);
    } catch (error) {
      if (isRevert(error)) return { kind: 'would-revert', supply, detail: revertName(error) };
      throw error;
    }

    if (!(await this.canPayGas(account))) return { kind: 'no-gas', supply };
    return { kind: 'eligible', supply };
  }

  async contractMismatch() {
    const code = await this.request('eth_getCode', [this.deployment.address, 'latest']);
    if (typeof code !== 'string' || /^0x0*$/.test(code)) return 'no code';
    const expected = [
      ['treasury', decode.address, TREASURY.toLowerCase()],
      ['merkleRoot', decode.bytes32, MERKLE_ROOT],
      ['MAX_SUPPLY', decode.uint, MAX_SUPPLY],
    ];
    for (const [name, read, value] of expected) {
      try {
        if (read(await this.call(encode.read(name))) !== value) return `${name}()`;
      } catch (error) {
        if (error instanceof BadAnswer || isRevert(error)) return `${name}()`;
        throw error;
      }
    }
    return null;
  }

  async canPayGas(account) {
    const balance = BigInt(await this.request('eth_getBalance', [account, 'latest']));
    if (balance === 0n) return false;
    // A failed quote must never open a signing prompt. Recheck on every claim.
    const price = await this.request('eth_gasPrice');
    let timer;
    try {
      const gas = await Promise.race([
        this.request('eth_estimateGas', [this.claimTx(account)]),
        new Promise((_, reject) => {
          timer = setTimeout(() => reject(new Error('Gas estimate timed out')), 15000);
        }),
      ]);
      for (const n of [price, gas]) {
        if (typeof n !== 'string' || !/^0x[1-9a-f][0-9a-f]*$/i.test(n)) throw new BadAnswer('Gas quote');
      }
      if (BigInt(gas) < 21000n) throw new BadAnswer('Gas below transaction minimum');
      return balance >= BigInt(gas) * BigInt(price);
    } catch (error) {
      if (isNoFunds(error)) return false;
      throw error;
    } finally {
      clearTimeout(timer);
    }
  }

  claimTx(account) {
    return { from: account, to: this.deployment.address, data: encode.claim(), value: '0x0' };
  }

  // One click, at most one transaction. The state leaves 'eligible' before the
  // first await, so a second click finds nothing to act on.
  async claim() {
    const run = ++this.run;
    const account = this.account;
    this.set({ kind: 'checking', claiming: true });

    const next = await this.safeInspect(run);
    if (run !== this.run) return;
    if (next.kind !== 'eligible' || this.account !== account) {
      this.set(next);
      return;
    }

    let now;
    try {
      now = await this.identity();
    } catch {
      if (run === this.run) this.set({ kind: 'read-error' });
      return;
    }
    if (run !== this.run) return;
    if (now.account !== account || now.chain !== CHAIN_ID) {
      this.reset();
      await this.refresh();
      return;
    }

    this.set({ kind: 'signing' });
    let hash;
    try {
      // The chain ID lets the wallet refuse if its network moves while the prompt is open.
      hash = await this.request('eth_sendTransaction', [{ ...this.claimTx(account), chainId: CHAIN_HEX }]);
    } catch (error) {
      if (run !== this.run) return;
      this.set({ kind: isUserRejection(error) ? 'rejected' : isNoFunds(error) ? 'no-gas' : 'send-failed' });
      return;
    }
    if (run !== this.run) return;
    if (typeof hash !== 'string' || !/^0x[0-9a-fA-F]{64}$/.test(hash)) {
      this.set({ kind: 'send-failed' });
      return;
    }
    await this.watch(hash, account, run);
  }

  async keepWatching() {
    if (this.state.slow) await this.watch(this.state.hash, this.account, ++this.run);
  }

  async watch(hash, account, run) {
    this.set({ kind: 'pending', hash });
    for (let i = 0; i < this.maxPolls; i++) {
      const receipt = await this.request('eth_getTransactionReceipt', [hash]).catch(() => null);
      if (run !== this.run) return;
      if (receipt) {
        await this.settle(receipt, hash, account, run);
        return;
      }
      await this.sleep(this.pollMs);
      if (run !== this.run) return;
    }
    // A sped-up transaction confirms under another hash, so ask the contract too.
    const claimed = await this.call(encode.claimed(account)).then(decode.bool).catch(() => false);
    if (run !== this.run) return;
    this.set(claimed ? { kind: 'claimed', replaced: true } : { kind: 'pending', hash, slow: true });
  }

  async settle(receipt, hash, account, run) {
    if (Number(receipt.status) !== 1) {
      this.set({ kind: 'reverted', hash });
      return;
    }
    const tokenId = mintedTokenId(receipt, this.deployment.address, account);
    if (tokenId === null) this.set({ kind: 'no-mint', hash });
    else await this.loadMetadata(hash, tokenId, run);
  }

  async readMetadata() {
    if (this.state.metadata !== 'unavailable') return;
    await this.loadMetadata(this.state.hash, this.state.tokenId, ++this.run);
  }

  async loadMetadata(hash, tokenId, run) {
    const confirmed = { kind: 'confirmed', hash, tokenId };
    this.set({ ...confirmed, metadata: 'loading' });
    let metadata = 'unavailable';
    // The node answering this read may be a block behind the one that had the receipt.
    for (let i = 0; i < 3 && metadata === 'unavailable'; i++) {
      if (i > 0) await this.sleep(this.pollMs);
      if (run !== this.run) return;
      try {
        metadata = parseTokenURI(decode.string(await this.call(encode.tokenURI(tokenId))));
      } catch { /* tried again, then shown as unavailable */ }
    }
    if (run === this.run) this.set({ ...confirmed, metadata });
  }
}
```

#### `site/js/codec.js`

```js
// The small part of the ABI this page needs. site/test/static.test.js derives
// every selector and the event topic again from abi/PST.json.
export const SELECTORS = {
  treasury: '0x61d027b3',
  merkleRoot: '0x2eb4a7ab',
  MAX_SUPPLY: '0x32cb6b0c',
  totalSupply: '0x18160ddd',
  claimed: '0xc884ef83',
  isAllowed: '0x8f4b3c02',
  claim: '0xb391c508',
  tokenURI: '0xc87b56dd',
};

export const ERRORS = {
  '0x646cf558': 'AlreadyClaimed',
  '0x09bde339': 'InvalidProof',
  '0x52df9fe5': 'SoldOut',
  '0x64a0ae92': 'ERC721InvalidReceiver',
};

export const TRANSFER_TOPIC = '0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef';
const ZERO_WORD = '0'.repeat(64);

const word = (value) => BigInt(value).toString(16).padStart(64, '0');

export const encode = {
  read: (name) => SELECTORS[name],
  claimed: (account) => SELECTORS.claimed + word(account),
  isAllowed: (account) => SELECTORS.isAllowed + word(account) + word(0x40) + word(0),
  claim: () => SELECTORS.claim + word(0x20) + word(0),
  tokenURI: (id) => SELECTORS.tokenURI + word(id),
};

// Thrown when a contract answers with something PST never would.
export class BadAnswer extends Error {}

function oneWord(hex) {
  if (typeof hex !== 'string' || !/^0x[0-9a-fA-F]{64}$/.test(hex)) throw new BadAnswer('Not a single word');
  return hex.slice(2).toLowerCase();
}

export const decode = {
  uint: (hex) => BigInt('0x' + oneWord(hex)),
  bytes32: (hex) => '0x' + oneWord(hex),
  address(hex) {
    const w = oneWord(hex);
    if (!w.startsWith('0'.repeat(24))) throw new BadAnswer('Not an address');
    return '0x' + w.slice(24);
  },
  bool(hex) {
    const n = BigInt('0x' + oneWord(hex));
    if (n > 1n) throw new BadAnswer('Not a boolean');
    return n === 1n;
  },
  string(hex) {
    if (typeof hex !== 'string' || !/^0x([0-9a-fA-F]{2})*$/.test(hex)) throw new BadAnswer('Not bytes');
    const body = hex.slice(2);
    const at = (offset) => {
      const part = body.slice(offset * 2, offset * 2 + 64);
      if (part.length !== 64) throw new BadAnswer('String cut short');
      return Number(BigInt('0x' + part));
    };
    const start = at(0);
    const length = at(start);
    const data = body.slice((start + 32) * 2, (start + 32 + length) * 2);
    if (data.length !== length * 2) throw new BadAnswer('String cut short');
    const bytes = Uint8Array.from(data.match(/../g) ?? [], (pair) => parseInt(pair, 16));
    return new TextDecoder('utf-8', { fatal: true }).decode(bytes);
  },
};

// The ID in PST's own Transfer from the zero address to the claimant, or null.
export function mintedTokenId(receipt, contract, claimant) {
  for (const log of receipt.logs ?? []) {
    const topics = log.topics ?? [];
    if (
      log.address?.toLowerCase() === contract.toLowerCase() &&
      topics.length === 4 &&
      topics[0].toLowerCase() === TRANSFER_TOPIC &&
      topics[1].slice(2) === ZERO_WORD &&
      topics[2].slice(2).toLowerCase() === word(claimant)
    ) {
      return BigInt(topics[3]);
    }
  }
  return null;
}

export function parseTokenURI(uri) {
  const prefix = 'data:application/json;base64,';
  if (!uri.startsWith(prefix)) throw new BadAnswer('Unexpected tokenURI');
  const bytes = Uint8Array.from(atob(uri.slice(prefix.length)), (c) => c.charCodeAt(0));
  const json = JSON.parse(new TextDecoder().decode(bytes));
  if (json === null || typeof json !== 'object' || Array.isArray(json)) throw new BadAnswer('Unexpected metadata');
  return json;
}

// Wallets nest the node's error at different depths.
function errorChain(error) {
  const chain = [];
  let e = error;
  while (e && typeof e === 'object' && chain.length < 5) {
    chain.push(e);
    e = e.originalError ?? e.cause ?? e.error ?? (typeof e.data === 'object' ? e.data : null);
  }
  return chain;
}

export function revertName(error) {
  for (const e of errorChain(error)) {
    const data = typeof e.data === 'string' ? e.data : '';
    const name = ERRORS[data.slice(0, 10).toLowerCase()];
    if (name) return name;
  }
  return null;
}

export const isRevert = (error) =>
  revertName(error) !== null || errorChain(error).some((e) => e.code === 3 || /revert/i.test(e.message ?? ''));

export const isUserRejection = (error) =>
  errorChain(error).some((e) => e.code === 4001 || e.code === 'ACTION_REJECTED');

export const isNoFunds = (error) => errorChain(error).some((e) => /insufficient funds/i.test(e.message ?? ''));
```

#### `site/js/config.js`

```js
// Fixed by the collection. The page refuses a contract that reports anything else.
export const CHAIN_ID = 11155111;
export const CHAIN_HEX = '0xaa36a7';
export const TREASURY = '0x4e0fA57Bde726079356537E2F34d671E9F41ADbc';
export const MERKLE_ROOT = '0x2d28386345be0603e2ca44176202d283b31533202b8070b80db670540dea8bb8';
export const MAX_SUPPLY = 28n;
export const EXPLORER = 'https://sepolia.etherscan.io';

// Checks deployment.json. An address of null means the collection is not deployed.
export function parseDeployment(raw) {
  if (raw === null || typeof raw !== 'object' || Array.isArray(raw)) {
    return { error: 'deployment.json is not a JSON object.' };
  }
  if (raw.chainId !== CHAIN_ID) {
    return { error: `deployment.json must hold chainId ${CHAIN_ID}.` };
  }
  if (raw.address === null) return { address: null, deployTx: null, deployBlock: null };
  if (typeof raw.address !== 'string' || !/^0x[0-9a-fA-F]{40}$/.test(raw.address) || /^0x0{40}$/.test(raw.address)) {
    return { error: 'The address in deployment.json is not a contract address.' };
  }
  const deployTx = raw.deployTx ?? null;
  if (deployTx !== null && !/^0x[0-9a-fA-F]{64}$/.test(deployTx)) {
    return { error: 'The deployTx in deployment.json is not a transaction hash.' };
  }
  const deployBlock = raw.deployBlock ?? null;
  if (deployBlock !== null && !(Number.isSafeInteger(deployBlock) && deployBlock > 0)) {
    return { error: 'The deployBlock in deployment.json is not a block number.' };
  }
  return { address: raw.address, deployTx, deployBlock };
}
```

#### `site/js/view.js`

```js
import { CHAIN_ID, EXPLORER, MAX_SUPPLY } from './config.js';

const recheck = { label: 'Check again', action: 'refresh' };
const off = (label) => ({ label, action: null });

const REVERTS = {
  AlreadyClaimed: 'The contract says this address has already claimed.',
  InvalidProof: 'The contract says this address is not on the allowlist.',
  SoldOut: 'The contract says no places are left.',
  ERC721InvalidReceiver: 'This account is a contract that does not accept ERC-721 tokens.',
};

// What each state shows: tone, title, body and one button.
const VIEWS = {
  'config-error': (s) => ({
    tone: 'stop', title: 'This copy of the page is not set up correctly',
    body: `${s.detail} Claiming is off.`, button: off('Claiming is off'),
  }),
  'not-deployed': () => ({
    tone: 'idle', title: 'The collection is not deployed',
    body: 'There is no contract to claim from yet, so the wallet button is off.', button: off('Claiming is off'),
  }),
  'no-wallet': () => ({
    tone: 'stop', title: 'No wallet found',
    body: 'Open this page in a browser with an Ethereum wallet extension, or in your wallet app’s own browser.',
    button: off('No wallet found'),
  }),
  disconnected: (s) => ({
    tone: 'ready', title: 'Connect a wallet to check your address',
    body: {
      declined: 'You declined the connection. Nothing was shared.',
      open: 'Your wallet already has a connection request open. Answer it there, then try again.',
      failed: 'The wallet did not connect. Unlock it and try again.',
    }[s.note] ?? 'The page reads your address and network. Connecting does not send a transaction.',
    button: { label: 'Connect wallet', action: 'connect' },
  }),
  connecting: () => ({
    tone: 'busy', title: 'Waiting for your wallet', body: 'Approve the connection in your wallet.',
    button: off('Connecting…'),
  }),
  switching: () => ({
    tone: 'busy', title: 'Waiting for your wallet', body: 'Approve the switch to Sepolia in your wallet.',
    button: off('Switching…'),
  }),
  checking: (s) => ({
    tone: 'busy', title: s.claiming ? 'Checking again before sending' : 'Checking your address',
    body: 'Reading the contract through your wallet.', button: off('Checking…'),
  }),
  'wrong-network': (s) => ({
    tone: 'stop', title: 'Wrong network',
    body: {
      declined: 'You declined the switch. This collection is only on Sepolia.',
      failed: 'The wallet did not switch. Turn on Sepolia among its test networks, then try again.',
    }[s.note] ?? 'Your wallet is on another network. This collection is only on Sepolia.',
    button: { label: 'Switch to Sepolia', action: 'switchChain' },
  }),
  mismatch: (s) => ({
    tone: 'stop', title: 'This contract does not match the collection',
    body: `${s.detail === 'no code'
      ? 'There is no contract at the listed address.'
      : `Its answer to ${s.detail} is not the expected one.`} Claiming is off.`,
    button: recheck,
  }),
  'not-allowlisted': () => ({
    tone: 'stop', title: 'This address is not on the allowlist',
    body: 'Switch accounts in your wallet if you meant to use another address.', button: recheck,
  }),
  claimed: (s) => ({
    tone: 'done', title: 'This address has already claimed',
    body: s.replaced
      ? 'The claim is recorded under a different transaction from the one this page was following. See your wallet’s activity.'
      : 'Each address can claim once, even if it has since transferred its token.',
    button: recheck,
  }),
  exhausted: (s) => ({
    tone: 'stop', title: 'The one available claim is gone',
    body: 'This deployment allows one mint in total, and it has been made. Transferring the token does not open another.'
      + (s.allowed ? '' : ' This address is not on the allowlist either.'),
    button: recheck,
  }),
  'in-flight': () => ({
    tone: 'busy', title: 'This account has an unconfirmed transaction',
    body: 'It may be a claim you already sent. Wait for it to confirm, then check again.', button: recheck,
  }),
  'would-revert': (s) => ({
    tone: 'stop', title: 'The claim would fail',
    body: `${REVERTS[s.detail] ?? 'The contract rejected a test run of the claim.'} Nothing was sent.`,
    button: recheck,
  }),
  'no-gas': () => ({
    tone: 'stop', title: 'You can claim, but need Sepolia ETH for gas',
    body: 'The token is free. Add a little Sepolia test ETH to this address for the network fee, then check again.',
    button: recheck,
  }),
  eligible: () => ({
    tone: 'ready', title: 'You can claim one token',
    body: 'It is free. You pay only the Sepolia network fee, which your wallet shows before you confirm.',
    button: { label: 'Claim for free', action: 'claim' },
  }),
  signing: () => ({
    tone: 'busy', title: 'Confirm the claim in your wallet', body: 'The amount should be 0 ETH plus gas.',
    button: off('Waiting for your wallet…'),
  }),
  rejected: () => ({
    tone: 'ready', title: 'You rejected the claim', body: 'Nothing was sent. You can still claim.',
    button: { label: 'Claim for free', action: 'claim' },
  }),
  'send-failed': () => ({
    tone: 'stop', title: 'The wallet did not confirm sending',
    body: 'Look at your wallet’s activity to see whether a claim went out, then check again.', button: recheck,
  }),
  pending: (s) => ({
    tone: 'busy', title: s.slow ? 'Still waiting for confirmation' : 'Claim sent, waiting for confirmation',
    body: s.slow ? 'The network has not confirmed it yet. Do not send another.' : 'This usually takes less than a minute.',
    button: s.slow ? { label: 'Keep waiting', action: 'keepWatching' } : off('Confirming…'),
  }),
  reverted: () => ({
    tone: 'stop', title: 'The claim failed on the network',
    body: 'The transaction was reverted. No token was minted, and the gas was spent.', button: recheck,
  }),
  'no-mint': () => ({
    tone: 'stop', title: 'Confirmed, but no mint was found',
    body: 'The transaction succeeded without minting a PST token to this address. Open it on Etherscan to see what happened.',
    button: off('Claiming is off'),
  }),
  confirmed: (s) => ({
    tone: 'done', title: `Token ${s.tokenId} is yours`,
    body: {
      loading: 'The claim is confirmed. Reading the token’s metadata.',
      unavailable: 'The claim is confirmed. Its metadata could not be read just now.',
    }[s.metadata] ?? 'The claim is confirmed. This is the metadata stored in the token.',
    button: s.metadata === 'unavailable' ? { label: 'Read metadata', action: 'readMetadata' } : off('Claimed'),
  }),
  'read-error': () => ({
    tone: 'stop', title: 'Could not read the contract',
    body: 'Your wallet’s connection to Sepolia did not answer. Nothing was sent.', button: recheck,
  }),
};

const text = (value) => (typeof value === 'string' ? value : JSON.stringify(value) ?? 'missing');

function metadataRows(metadata) {
  if (!metadata || typeof metadata !== 'object') return [];
  const { words } = metadata;
  return [
    ['Name', text(metadata.name)],
    ['Tile', text(metadata.tile)],
    ['Tile ID', text(metadata.tile_id)],
    ['Words', Array.isArray(words) ? words.map(text).join(', ') || 'none' : text(words)],
    ['$PLACE', text(metadata.$PLACE)],
    ['Place value', text(metadata.place_value)],
    ['Holder', text(metadata.holder_address)],
    ['Bound key', metadata.bound_key === null ? 'none' : text(metadata.bound_key)],
  ];
}

export function describe(state, deployment) {
  const address = deployment.address ?? null;
  const facts = [];
  if (state.account) facts.push(['Your address', state.account]);
  if (state.chain) facts.push(['Your network', state.chain === CHAIN_ID ? 'Sepolia' : `Chain ${state.chain}`]);
  if (state.supply !== undefined) facts.push(['Minted', `${state.supply} of ${MAX_SUPPLY}`]);
  const links = [];
  if (state.tokenId !== undefined) {
    links.push({ label: `Token ${state.tokenId} on Etherscan`, href: `${EXPLORER}/nft/${address}/${state.tokenId}` });
  }
  if (state.hash) links.push({ label: 'Transaction on Etherscan', href: `${EXPLORER}/tx/${state.hash}` });
  if (address) links.push({ label: 'Contract on Etherscan', href: `${EXPLORER}/address/${address}` });
  return { ...VIEWS[state.kind](state), facts, links, metadata: metadataRows(state.metadata) };
}
```

#### `site/style.css`

```css
:root {
  --paper: #f7f5ee;
  --ground: #eceadf;
  --ink: #141414;
  --soft: #4a4a44;
  --line: #c9c5b4;
  --blue: #3b4cca;
  --orange: #e85d2a;
  --green: #04704f;
  --red: #a8330a;
  --sans: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  --mono: ui-monospace, "SFMono-Regular", Menlo, Consolas, monospace;
}
* { box-sizing: border-box; }
[hidden] { display: none !important; }
body {
  margin: 0;
  background: var(--ground);
  color: var(--ink);
  font: 1rem/1.5 var(--sans);
}
.bar, main { max-width: 68rem; margin: 0 auto; padding-inline: 1.25rem; }
.bar { display: flex; justify-content: space-between; align-items: center; padding-block: .75rem; }
.brand { font-weight: 800; font-size: 1.25rem; }
.net { font-size: .875rem; font-weight: 600; border: 2px solid var(--ink); padding: .1rem .5rem; background: var(--paper); }

h1 { font-size: clamp(1.75rem, 1.2rem + 2.4vw, 3rem); line-height: 1.1; margin: 0 0 .5rem; text-wrap: balance; }
h2 { font-size: 1.375rem; line-height: 1.25; margin: 0 0 .5rem; text-wrap: balance; }
p { margin: 0 0 1rem; max-width: 65ch; text-wrap: pretty; }
a { color: var(--blue); }
main > section { padding-block: 2rem; border-top: 2px solid var(--ink); }

.top { display: grid; gap: 1.25rem; padding-block: .5rem 2.5rem; }
.lede { margin: 0; color: var(--soft); font-size: 1.0625rem; }

.claim {
  --tone: var(--soft);
  background: var(--paper); border: 2px solid var(--ink); padding: 1.25rem; align-self: start; min-width: 0;
}
.claim[data-tone="ready"] { --tone: var(--blue); }
.claim[data-tone="busy"] { --tone: var(--orange); }
.claim[data-tone="done"] { --tone: var(--green); }
.claim[data-tone="stop"] { --tone: var(--red); }
.claim h2::before {
  content: ""; display: inline-block; width: .7em; height: .7em; margin-right: .5em; background: var(--tone);
}
/* Room for the usual length of text, so the button stays put between states. */
.claim [role="status"] { min-height: 8.5rem; }
button {
  width: 100%; min-height: 3rem; padding: .6rem 1rem;
  border: 2px solid var(--blue); border-radius: 0; background: var(--blue); color: #fff;
  font: 700 1rem/1.2 var(--sans); cursor: pointer;
}
button:hover:enabled { background: #2b39a3; border-color: #2b39a3; }
button:disabled { background: transparent; border-color: var(--line); color: var(--soft); cursor: default; }
:focus-visible { outline: 3px solid var(--orange); outline-offset: 3px; }

.rows { margin: 1rem 0; }
.rows div { padding-block: .4rem; border-top: 1px solid var(--line); }
.rows dt { font-size: .875rem; color: var(--soft); }
.rows dd { margin: 0; font: .875rem/1.45 var(--mono); overflow-wrap: anywhere; }
.links { list-style: none; margin: 1rem 0 0; padding: 0; }
.links a { display: inline-block; padding-block: .25rem; }

.tiles { margin: 0; }
.tiles svg { display: block; width: 100%; max-width: 24rem; }
.tiles path { stroke: var(--ink); stroke-width: 2; stroke-linejoin: round; }
.kite { fill: var(--blue); }
.dart { fill: var(--orange); }
figcaption { margin-top: .75rem; font-size: .875rem; color: var(--soft); max-width: 24rem; }

.terms { margin: 1rem 0 0; display: grid; gap: 1.25rem 2.5rem; }
.terms dt { font-weight: 700; }
.terms dd { margin: .15rem 0 0; color: var(--soft); max-width: 60ch; }
.line { margin: 0; padding-left: 2.2rem; columns: 9rem; font-size: .9375rem; }
.line li::marker { color: var(--soft); font-variant-numeric: tabular-nums; }

@media (min-width: 40rem) {
  .terms { grid-template-columns: 1fr 1fr; }
}
@media (min-width: 56rem) {
  .top { grid-template: auto 1fr / 1fr 26rem; column-gap: 3.5rem; padding-block: 2rem 3rem; }
  .intro { grid-area: 1 / 1; }
  .claim { grid-area: 1 / 2 / 3 / 3; }
  .tiles { grid-area: 2 / 1; }
}
```

</details>
