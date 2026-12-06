# QubitCats' quantum-resistance claim: audit verdict, and the NFT launchpad built on the same technology

## 1. The answer

**The audit.** The claim is true in substance but overstated: the hash lock exists and works as described for direct moves, one sentence is false as written, and the protection is narrower than the wording suggests.

- **The lock is real.** A vaulted cat is owned by the QubitCats contract itself, not by a wallet. To move it, release it or list it, the contract checks a one-time Winternitz signature built only from Keccak-256. No wallet key, approval, admin or upgrade path can move it. The deployed code matches its published source byte for byte.
- **One sentence is false as written.** "The contract moves it only on a one-time hash signature" does not hold for a market purchase. `buy` moves a listed cat to the buyer's key with no signature in the transaction. It relies on the seller's earlier signed listing plus payment of the exact price. That is the seller's own delegation, not a theft path.
- **"Your wallet just pays gas" is half true.** It holds when a wallet relays a signed action for a cat already held. In a purchase, the paying wallet also chooses the key that receives the cat, and ETH proceeds are withdrawn under ordinary wallet authority.
- **"Shor's algorithm doesn't break hashes" holds for this lock, under assumptions.** Forging a signed move needs hash-inversion work that Shor's algorithm does not speed up. The argument is heuristic: there is no proved security level for this construction. It protects control of a vaulted token only. Ethereum's consensus, transaction inclusion, ETH and any cat after it leaves the vault still depend on elliptic curves, as the site's own first sentence concedes.
- **The main practical risk is signing twice with one key.** The released QubitCats web client can be led to do that (finding Q-1). Once two different signatures exist under one still-current key, a forgery costs a median of 2^60.95 Keccak-256 hashes, and 2^34.33 for the weakest twentieth of cases, against 2^256 after one signature. No quantum computer is needed.

**The launchpad.** The request was to build a launchpad "if it's true". I judged the condition met in substance: the technology exists and does what is claimed for direct moves, and every qualification is an overstated sentence, a stated assumption or a client defect with a known remedy. That is my judgement as orchestrator, not a finding of the audit. If the condition is read as "every sentence is literally true", it is not met, and the launchpad should be treated as an extra.

What exists is **HashVault Launchpad**, source code only:

- Repository: `https://github.com/identity-md-launches/goal-3673-https-qubitcats-com-market-nft-claim-qua.git`
- Commit: `46bcc8142c0af91d46d79bcdf832c929719d0c1b`

It is not deployed, not published, not independently audited, and experimental. No contract address exists for it. Nothing in it makes Ethereum quantum-safe at the base layer. Its test suites pass (183 Solidity tests and 65 Node tests, rerun by me at that commit). One residual I found while writing this up is open and unfixed (N-1 in section 7.6).

## 2. What was examined

| Item | Value |
|---|---|
| Site | `https://qubitcats.com/#/market` |
| Chain and pin | Ethereum mainnet (chain 1), block 26572324, hash `0x02c3d1fe26b3ae25af7087a19ad9a8abcaa71e7f1148d22e39ea0965dbba25ba`, 2026-12-06 16:22:47 UTC |
| Vault, NFT, market and verifier | `QVault721` at `0x3fE0AcebC6dF928BC480f1a24811c4c216b95A59`; runtime 15,791 bytes, Keccak-256 `0x5c42fe59a82531630e746c025f7958f348683f9b32318ed2f80d69f6e8691f0c` |
| Batch purchase helper | `QSweep` at `0x0bFC8ed3a00B5dC4f8c0fD781d5FfD90Da0a333e`; runtime 2,102 bytes, Keccak-256 `0xc4976ecafcef914bd4bf0c242f23e8b4d645f5ca7e5287eade59e8369a80207f` |
| Source | Sourcify exact match (creation and runtime) for both; `src/QVault721.sol`, solc 0.8.28, optimizer 2000 runs; source SHA-256 `738d2768d04bf1eec482717a2f76ce34ae2060a70eee9dd302b1b97cdb16f145` |
| Deployment | tx `0x4f732e86506f3199eb2f42375e6c2c70bee9a618f1a5cb52614dd26c1dee3505`, block 26569640; not a proxy; no external verifier or library |
| Web client | `https://qubitcats.com/assets/index-CjoFxyxQ.js`, 861,463 bytes, SHA-256 `aed02e2ddfa1c78d13159a090e4e72548109b40d152797dbfb8474037b4b5782` |

The site's production bundle is wired to these two addresses (`deployment-evidence/market-contract`). The contract was about 2,700 blocks old at the pin, and its own source header calls it "Experimental and unaudited" (`vault-review/one-time-verifier`).

The work was 13 research items and 13 code targets, each done by a separate worker and all accepted. Acceptance means a result was delivered in the required form. It is not a certification. Results are cited below as `batch/item`.

I re-read the pinned state myself through an Ethereum archive node while writing this. The block hash and both code hashes equal the values above. `ownerOf(7169)` is the vault contract, `commitmentOf(7169)` is `0x54fb88ae…8bc7`, `commitmentOf(8382)` is `0x04e2713c…3c60`, `QSweep.cats()` is the vault, and `DOMAIN_M` equals `keccak256("QVault721.v1.message")`. An `eth_call` of `transferFrom` on vaulted token 7169 reverts with `AlreadyVaulted()`. These agree with the workers' reports.

## 3. The claim, sentence by sentence

| Sentence on the site | Verdict | Evidence |
|---|---|---|
| "Neither Bitcoin nor Ethereum is quantum-safe at the base layer. Both sign with the same elliptic curve." | Supported for Ethereum. The Bitcoin half was not examined by any item. | `quantum-model/security-assumptions` |
| "Add a hash-based lock on top." | Supported. The lock is an application-layer rule in one contract. | `vault-review/one-time-verifier`, `vault-review/custody` |
| "A vaulted cat has no wallet owner." | Supported. | `vault-review/custody`, `deployment-evidence/market-contract` |
| "The contract moves it only on a one-time hash signature, checked on chain with Keccak-256." | Supported for `vaultTransfer`, `unvault` and `list`. Contradicted as a universal statement: `buy` checks no signature. | `vault-review/one-time-verifier`, `vault-review/market-settlement`, `e02-purchase-authority/payer-boundary` |
| "Your wallet just pays gas." | Supported for relaying a held cat's signed action. Not true for purchases or ETH proceeds. | `signing-client/key-lifecycle`, `e02-purchase-authority/payer-boundary` |
| "Shor's algorithm breaks elliptic curves. It doesn't break hashes." | Supported with assumptions, for control of a vaulted token only. Heuristic, no proved level. | `quantum-model/security-assumptions`, `e02-crypto-basis/construction`, `e03-crypto-conclusion/qualified-claim` |
| Implied: each key signs once. | Enforced on chain per token. Off chain it rests on the client, which has defect Q-1. | `vault-review/one-time-verifier`, `e03-client-journal/record-lifecycle`, `e04-double-sign-cost/forgery-cost` |

### 3.1 No wallet owner: supported

`ownerOf` of a vaulted cat returns the contract's own address. Control is recorded separately as a commitment: a Keccak-256 hash binding the chain id, the contract, the token id and the public root of a one-time key.

`vault-review/custody` traced every way the owner record or the commitment can change:

| Transition | Who authorises it |
|---|---|
| `reserve` then `mint` | The minter's reservation; the token enters the vault directly under the reserved root and never has a wallet owner |
| `vaultTransfer` (vault to vault) | A one-time signature by the current key over the new root; anyone may relay it |
| `unvault` (release to an address) | A one-time signature by the current key over the recipient |
| `list` | A one-time signature by the current key over the sale terms and the seller's next root |
| `buy` | A live listing, the exact price and the expected commitment; no signature (section 3.2) |
| `vault` (re-entry) | The wallet owner, an approved address or an operator of a released cat |
| `transferFrom`, `approve` | Rejected for a vaulted cat before caller permissions are even checked |

There is no admin, pause, rescue, burn, migration, upgrade, fallback or `delegatecall`. A lost vault key has no recovery path. The same item observed token 7169 at the pin: owned by the contract, vaulted, no approval, never released.

After `unvault` the cat is an ordinary ERC-721 owned by an elliptic-curve address, and ordinary owner and operator powers apply at once.

### 3.2 "Only on a one-time hash signature": true for direct moves, false for purchases

**What the verifier checks** (`vault-review/one-time-verifier`, confirmed by `e02-crypto-basis/construction`). It is a Winternitz one-time signature with 32-byte values, base-16 digits, 64 message digits and 3 checksum digits, so 67 hash chains. Every hash is the EVM's Keccak-256:

- chain step: `keccak256(pkSeed ‖ chain index ‖ step ‖ value)`, 66 bytes;
- public root: `keccak256(pkSeed ‖ 67 chain tips)`;
- signed digest: `keccak256(abi.encode(DOMAIN_M, block.chainid, contract, action, tokenId, currentCommitment, target, rand))`.

The target is the new root for a transfer, the recipient for a release, and a hash of the full sale terms for a listing. A front-runner who copies a signature from the mempool can only submit the same effect. The check never reads `msg.sender`.

**Single use on chain.** Each signed call replaces or deletes the commitment in the same call, and a commitment that was ever installed can never be installed again.

**Evidence from the chain.** For the `list` of token 8382 (tx `0xe2027b34eb2b299b4efd53ff746556a8eebe28e472a58df6780cbbf005435ad0`, block 26569791), the worker recomputed the root from the calldata signature offline: 480 chain hashes, checksum 458. The result equals the commitment stored before the call. Replaying the same calldata succeeds against the state one block earlier and reverts with `BadSignature` at the pin. `e02-crypto-basis/construction` reproduced the vector with its own code. This is one transition; no `vaultTransfer` or `unvault` was sampled.

**The exception.** `buy(tokenId, buyerRoot, expectedCommitment)` verifies no signature. It requires a live listing, a matching commitment and `msg.value` equal to the price, then installs the root the payer supplies (`vault-review/market-settlement`). The seller's earlier `list` signature fixed the price, payout address, expiry, cancel hash and the seller's own next root. It did not name a buyer or the buyer's key.

- Observed sale: token 5713, listed in tx `0xa31621bee302d0a36a504675882775b6806f3f13800a8317a752a8695e09e86c` and bought in tx `0xd09df6e2a83c50817112fc5e28df9ba71f60323e706cc9dd7d6e71bc21a97262` (block 26570068). The purchase calldata is 100 bytes with no signature.
- Consequence: once a listing is on chain, whoever pays first takes the cat, until expiry, cancellation or a re-key. A listing signed with no cancel hash and no expiry can only be ended by signing again with the new key.
- This is authorised delegation. Every sale traces back to a hash signature by the holder, and no sale can happen without one. But the sentence "moves it only on a one-time hash signature" is not true of the transaction that moves the cat.

### 3.3 "Your wallet just pays gas": true for relaying, not for buying

In the released client every one-time key is derived from a random 32-byte seed in the vault file, together with the chain id, the contract and the token id. The wallet address is not an input to any key, message or commitment (`signing-client/key-lifecycle`). Control of the gas wallet gives no control over a cat already held under an independent vault key.

`e02-purchase-authority/payer-boundary` compiled the unchanged verified sources and ran 10 local Foundry tests (10 passed, 0 failed). They show:

- A payer cannot buy an unlisted cat, cannot change a listing's price or payout, and cannot move a held cat with wallet authority alone.
- The paying transaction chooses the root that receives a purchased cat. Whoever controls the paying account before settlement can direct the purchase to a different key. The reporter rates this medium, conditional on compromise of the paying account, and not a custody bypass.
- `QSweep` forwards purchases unchanged and adds only refund routing and batch limits.
- Sale proceeds and fees (2%) are credited to addresses and withdrawn under ordinary wallet authority.

The buyer roots in those tests were opaque values, not keys shown to be usable, and `vm.prank` stands in for call authority, not for a real wallet compromise.

### 3.4 "Shor doesn't break hashes": supported with assumptions, for the vault only

`quantum-model/security-assumptions` separates three layers:

| Layer | Rests on | Quantum exposure |
|---|---|---|
| The vault's authorisation rule | Hash properties of Keccak-256, single use, message binding, no other transfer path | Generic search only (Grover), if no elliptic-curve bypass exists |
| The wallet that submits and pays | secp256k1 ECDSA | Shor recovers the key from a public key. A compromised payer can delay or front-run, but cannot authorise a vault move |
| Ethereum consensus and finality | Validator BLS signatures | Not quantum-safe. No contract rule protects against a break of consensus |

The contract can lift only the first layer. Sections 3.1 and 3.2 show no elliptic-curve bypass for a held, unlisted cat.

**How strong is that layer?** `e03-crypto-conclusion/qualified-claim` read the primary papers and mapped the code onto them:

- The chain step is exactly the "simple" tweakable hash of the SPHINCS+ framework (eprint 2019/1086, Construction 7), used as in WOTS-TW (eprint 2022/346, Theorem 1). It is **not** RFC 8391 WOTS+, which keys and masks every step. Calling it "WOTS+" is loose.
- The checksum is equivalent to RFC 8391 section 3.1.5 for these parameters, so one signature cannot be turned into a signature on another message by advancing chains.
- Several theorem conditions are not met. These are limits of the argument, not breaks:
  - the root is public before signing, while the theorem is non-adaptive;
  - the root hash is separated from chain hashes only by input length;
  - the message hash is unkeyed, with a `rand` the contract never constrains;
  - chain tweaks carry no per-key prefix, so a fresh random `pkSeed` per key is a hard precondition that the contract does not enforce.
- The defensible wording is "about 2^128 generic quantum queries, with Keccak-256 modelled as a quantum random oracle and one property conjectured". There is **no proved bit-security level**. Query counts are not physical cost estimates.

No quantum or classical forgery was found or demonstrated against a key that has signed once.

### 3.5 One signature per key: enforced on chain, fragile off chain

The contract accepts one signature per installed commitment (section 3.2). Three things it cannot see:

- two different messages signed off chain under one key before either is mined;
- the same root committed on two different tokens (the used-commitment record is per token);
- how keys and `pkSeed` are generated.

All of that rests on the client. Three items examined it, each correcting the one before:

- `signing-client/key-lifecycle` read the key derivation and the retry rule: an identical retry returns the stored signature, and a different message under a spent key is refused.
- `e02-client-state/single-use-state` found that signing is serialised by a Web Lock (`navigator.locks`, name `qv.sign`) and refused where Web Locks are missing. Its tests were a model of the code, not the code.
- `e03-client-journal/record-lifecycle` executed the real bundle in Node, with only the page render removed and with shims for storage, locks and time. Retries, changed targets, two tabs, missing Web Locks, same-seed import, storage failure and reload all held. One sequence failed: finding Q-1 below.

### 3.6 Client and contract agree

`e03-domain-compatibility/domain-encoding` ran code extracted verbatim from the pinned bundle against the unchanged verified Solidity. Commitments, message digests and listing targets were equal, and a client-made TRANSFER and LIST signature were accepted and rejected when tampered (4 Foundry tests passed, 0 failed). UNVAULT was compared by source only. It used one synthetic seed and token 42.

## 4. Findings against QubitCats

| ID | Severity | Finding |
|---|---|---|
| Q-1 | High | The released client can sign two different messages under one key: Forget, then import of an older backup |
| Q-2 | Claim accuracy; medium for a compromised payer | A purchase moves a cat with no signature; the paying wallet chooses the receiving key |
| Q-3 | Medium (design) | The construction is not RFC 8391 WOTS+; key separation depends on an unenforced fresh `pkSeed`; no proved level |
| Q-4 | Medium (design) | The contract cannot prevent cross-token root reuse or off-chain double signing |
| Q-5 | Low, inherent | A backup restored in a second browser signs again |
| Q-6 | Low | A direct overwrite of the client's storage can drop a spent record |

### Q-1 (high): Forget, then import of an older backup, yields a second signature

- **Source.** `e03-client-journal/record-lifecycle` (its R1), costed by `e04-double-sign-cost/forgery-cost`.
- **Sequence.** Create a vault file. Download a backup. Sign an action whose transaction is then dropped or still pending. Click Forget. Import the earlier backup. Sign a different action for the same token. Forget erases the vault file from the browser without archiving it, so the spent record is gone and the client signs again under the same key.
- **Executed.** With the real bundle, a synthetic seed, token 7, key index 0 and injected chain state: digests `ac07fad6…7e2a` and `6b64c697…b1f8` under one commitment.
- **Prerequisites.** The user's own Forget and import, while the first transaction is unmined. An outsider cannot trigger it.
- **Cost to exploit.** Exact per pair, over 60,000 random pairs of signed digests, the number of Keccak-256 digest trials needed to forge a third message:

| After two different signatures under one current key | log2 of digest trials |
|---|---|
| Median | 60.95 |
| Mean | 56.72 |
| 5th percentile | 34.33 |
| 95th percentile | 75.57 |
| Minimum, maximum in the sample | 23.35, 96.58 |
| For comparison, after one signature | 256 |

  The cost is the same for a transfer to the attacker's key and a release to the attacker's address, because the contract never constrains `rand`. A C reimplementation at full parameters forged on a deliberately chosen weak pair: predicted 2^23.24 trials, measured 2^23.15, and the forgery passed its own copy of the contract's check.
- **My re-check.** I recomputed the distribution with my own exact dynamic program over 20,000 random pairs: median 60.95, mean 56.70, 5th percentile 34.41, 95th percentile 75.32. Every statistic is within 0.25 bit of the worker's.
- **Severity.** The client item rated this medium before the cost was known. With the cost known, the cost item and I rate it high: the cheap tail is within reach of one GPU by the cost item's estimate (not benchmarked), and the median within reach of a large GPU farm.
- **Limits.** No transaction was sent and no real key was used. The two signatures were not verified on chain; section 3.6 shows client signatures verify for TRANSFER and LIST, and UNVAULT by source only. The Forget and Import wiring was read statically in a UI chunk that was not pinned by hash. The Grover figures in the cost item are marked conjecture by their author and are not quoted here.
- **Remedy.** Archive on Forget, or keep a permanent per-seed record of every spent commitment, merge it on import, and refuse an import whose records are older than known spent records. The contract cannot fix this.

### Q-2: purchases move a cat without a signature

Described in sections 3.2 and 3.3. Remedy for the claim: say that a listing is a standing signed offer that anyone may accept by paying. Remedy for the payer exposure: a buyer who wants the acquisition bound to a key must treat the paying wallet as part of the trust boundary until the purchase is mined.

### Q-3 and Q-4: the construction and what the chain cannot see

Described in sections 3.4 and 3.5. `e03-crypto-conclusion/qualified-claim` lists the conditions for reusing the scheme safely: a per-key or per-token prefix in the chain tweak, a type-separated root, `rand` fixed after the target, a fresh `pkSeed`, and single use. The launchpad adopts these (section 7.2).

### Q-5 and Q-6

A vault file restored into another browser has no record of what the first browser signed, so it signs again. No client state can prevent that, and the site warns about it. A script or person that overwrites the client's storage with an older copy can also drop a spent record; this is outside the ordinary interface. Both from `e03-client-journal/record-lifecycle` (its R2, R3).

### Other properties users should know

- A lost vault file means a frozen cat. A wrong `newRoot` also freezes it permanently.
- Anyone who knows a listing's cancel secret can cancel it.
- An operator approved by the wallet owner of a released cat can vault it under the operator's own root. That is the same power as `transferFrom`.

## 5. Corrections made along the way

Later items corrected earlier ones. The final position is the one in sections 3 and 4.

| Earlier statement | Correction | Corrected by |
|---|---|---|
| The client uses `QV.commitment` and `QV.message` domains that differ from the contract's (reported as an integration blocker) | Withdrawn. Those strings occur 0 times in the bundle. The client's protocol domains are the contract's `QVault721.v1.*` strings; `QV.sk`, `QV.pkseed`, `QV.rand` and `QV.cancel` are client-only derivation labels | `e03-domain-compatibility/domain-encoding` |
| A 15-minute `localStorage` busy flag guards signing | The signing mutex is the Web Lock `qv.sign`. The busy flag only blocks Forget during a purchase | `e02-client-state/single-use-state` |
| "No ordinary path exposes two signatures" | Narrowed: Forget then import does (Q-1) | `e03-client-journal/record-lifecycle` |
| `signing-client/key-lifecycle` opens with "CONTRADICTED" | That label answers "can the gas wallet control the keys?". Its finding is that wallet separation holds | orchestrator, episode 2 |
| Generic attacks improve with the number of chain positions; a 2^85 quantum collision figure | Multi-target gain applies only if `pkSeed` is reused. The 2^85 figure is an unsourced query count for a scenario where one party controls both target and `rand`; it is not a security level | `e03-crypto-conclusion/qualified-claim` |
| `e02-crypto-basis/construction` wrote that all moves require a signature | Not for `buy` | orchestrator, from `vault-review/market-settlement` |
| My own rough estimate of 2^35 to 2^40 trials after a double signature | Wrong: too narrow. The measured distribution is in Q-1 | `e04-double-sign-cost/forgery-cost` |

`goal.json` shows one result with a flagged source check, `e03-crypto-conclusion/qualified-claim`, and does not say why. That item says it read both papers from web.archive.org copies because eprint.iacr.org refused its requests, so page numbers and wording may differ from the current eprint revisions.

## 6. Why the launchpad was built

The condition was "if it's true". I applied this test: is the technology real, meaning a hash-based one-time-signature lock over an NFT, checked on chain, with no elliptic-curve bypass? The audit found no custody bypass, no unsupported primitive and no contract defect. What it found instead is an overstated sentence (purchases), a narrower scope than the wording suggests (application layer, heuristic), and a client defect with a known remedy (Q-1).

So the launchpad was built to keep the lock and answer each qualification rather than copy QubitCats. This decision is mine and no independent party reviewed it.

## 7. The launchpad

### 7.1 Where it is and what state it is in

- Repository: `https://github.com/identity-md-launches/goal-3673-https-qubitcats-com-market-nft-claim-qua.git`
- Commit: `46bcc8142c0af91d46d79bcdf832c929719d0c1b` (MIT licence)
- Built in two batches: `e04-launchpad`, 9 targets, all landed; then `e05-repair`, 4 targets, all landed. No target is stuck or open.

**Status: source only.** Nothing is deployed. No address exists. The web page was never published or opened in a real browser. No transaction was ever sent by this goal, which had no means to deploy or publish. It has had no independent audit. Treat it as experimental.

### 7.2 What it contains

| Path | What |
|---|---|
| `src/HashVaultLaunchpad.sol` | Permissionless factory and registry. `createCollection(name, symbol, baseURI, maxSupply, mintPrice, creator)` deploys a collection. No owner, no fee, no authority over collections |
| `src/HashVault721.sol` | ERC-721 collection whose tokens are minted straight into the vault. `mintVaultedAt`, `vaultTransfer`, `unvault`, `vault`, `withdraw` |
| `src/lib/WotsLib.sol` | The Keccak-256 Winternitz verifier |
| `client/` | Dependency-free Node client and the `hashvault` command-line tool: `init`, `create-collection`, `mint`, `receive`, `transfer`, `unvault`, `status`, `export`, `import`, `forget`. It holds no wallet and sends nothing; it prints calldata to send from any wallet |
| `web/` | A static page that builds the same calls through a browser wallet. Its `config.json` ships with an empty launchpad address and chain id |
| `docs/` | `SPEC.md` (byte layouts), `REVIEW.md` (in-repository adversarial review), `SECURITY.md`, `AUDIT.md`, ABIs |
| `test/` | Foundry tests, including 22 vectors generated by the client and checked by the contracts |

How the design answers each audit qualification (`e04-launchpad/foundation`, `/collection`, `/client-core`; I read the three Solidity files at the commit and confirm the contract rows):

| Audit qualification | In HashVault |
|---|---|
| A purchase moved a cat with no fresh signature (Q-2) | There is no listing or purchase function. Every change of control of a vaulted token needs a fresh signature by the current key |
| Chain tweaks had no per-key or per-token context (Q-3) | Every chain step hashes `pkSeed ‖ 0x01 ‖ ctx ‖ chain ‖ step ‖ value`, where `ctx` binds chain id, collection and token id |
| The root was separated from chain steps only by length (Q-3) | The root hash starts `pkSeed ‖ 0x02 ‖ ctx`, a different type byte |
| `rand` was arbitrary (Q-3) | The client derives `rand` from the seed and the whole message, so a retry reproduces the same signature. The contract still does not constrain `rand` |
| Forget then import lost spent records (Q-1) | The client journal never deletes a spent record. `forget` removes only unused keys. On import, spent beats unused and a conflicting spent record is refused. A rolled-back journal is refused before signing |
| Admin and upgrade powers | None, as in QVault721: no owner, upgrade, pause, `delegatecall` or `selfdestruct` |

What it does not have, as a launchpad product: a marketplace (left out on purpose), allowlists or sale phases, royalties, metadata reveal, per-wallet mint limits, or a deployed site. Mint is a fixed price with sequential ids, and `baseURI` is fixed at creation. Receiving a token means the recipient derives a root for that token id and hands it to the sender out of band.

### 7.3 Tests

Reported by the last target, `e05-repair/release-docs`: 183 Foundry tests passed, 0 failed, 0 skipped, in 13 suites; 61 Node tests passed, 0 failed; `forge fmt --check` clean; generated vectors up to date.

My own rerun of commit `46bcc81` (forge 1.9.0, solc 0.8.26, Node 24). I am the orchestrator, so this is a check, not an independent one:

| Command | Result |
|---|---|
| `forge test` | 183 passed, 0 failed, 0 skipped, 13 suites |
| `forge test --match-path 'test/adversarial/*'` | 44 passed, 0 failed, 6 suites |
| Invariants (inside the above) | 6 invariants, 64 runs × depth 40, 2,560 handler calls; all hold |
| `forge fmt --check` | clean |
| `node client/scripts/gen-vectors.mjs --check` | up to date |
| `node --test client/test/*.test.mjs` | 17 passed, 0 failed |
| `node --test client/cli-test/*.test.mjs` | 22 passed, 0 failed |
| `node --test web/test/*.test.mjs` | 22 passed, 0 failed |
| `node --test client/scripts/gen-vectors.test.mjs` | 4 passed, 0 failed |
| `forge build --sizes` | `HashVault721` runtime 8,212 bytes; `HashVaultLaunchpad` 11,053 bytes |

What the tests cover, as their authors report: verifier vectors and fuzzing (`/foundation`); every revert, replay, cross-token, cross-collection and cross-chain-id signature (`/collection`); an end-to-end create, mint, rotate, transfer, unvault and withdraw through the factory (`/factory`); client signatures accepted and tampered ones rejected by the contracts (`/client-vectors`); forgery attempts, wallet-only attacks, reentrancy and gas ceilings (`/adversarial`). The web tests run against a stub provider, not a wallet.

### 7.4 Findings of the in-repository review, and the repair

`e04-launchpad/adversarial` reviewed the contracts as an adversary and wrote `docs/REVIEW.md`. Its properties P1 to P11 hold. It found two defects of the launchpad's own. The `e05-repair` batch closed both, as far as the regression tests show.

| ID | Severity | Finding | State at `46bcc81` |
|---|---|---|---|
| F-1 | High | `mintVaulted(bytes32[])` did not bind the token ids its roots were derived for. A racing mint shifted the ids and froze paid tokens | Closed. `mintVaultedAt(firstTokenId, roots)` is the only mint and reverts with `UnexpectedFirstToken`, charging nothing, when another mint landed first. The CLI and the page send only that call (`e05-repair/vault-rules`, `/client-guarded-mint`, `/web-guarded-mint`) |
| F-2 | Medium by its reviewer; I weighed it high | Roots were unique across a collection, so a watcher could install a pending transfer's `newRoot` elsewhere first. The transfer then reverted with its signature public, leaving the token stuck or the holder signing twice | Closed. Uniqueness is now per commitment, which binds the token id, so a copy on another token blocks nothing. A root still cannot return to the same token (`e05-repair/vault-rules`) |
| F-3 | Informational | A chain-id change freezes vaulted tokens on the new id | Open, accepted, by design |
| F-4 | Informational | ETH forced into a collection without a call is stranded | Open, accepted |
| F-5 | Informational | `unvault` runs no receiver hook; a contract that cannot hold ERC-721 strands the token | Open, accepted |
| F-6 | Informational | An operator can vault the owner's released token under its own root | Open, accepted |

I confirmed in the source at `46bcc81` that the unguarded mint is gone and that `_install` records and checks the commitment, not the root.

Residuals the documents state: a raced minter pays gas for a reverted transaction, and mint ordering at launch is an MEV question.

### 7.5 The double-signature exposure applies to the launchpad too

HashVault uses the same digit and checksum layout as QVault721 (`WotsLib.digits`, which I read), and its contract does not constrain `rand`. The forgery cost after two signatures under one key is therefore expected to be the distribution in Q-1. That was reasoned from the equal parameters and was not measured on HashVault (`e05-repair/release-docs`).

The contract cannot see a second signature. The client journal is the only guard. It can be defeated by a lost or stale journal, a seed copied to a second machine, or the CLI's `--force` flag. `e04-double-sign-cost/forgery-cost` notes that removing the free `rand` would shrink the attacker's search space but not remove the attack, and that the robust fix is a stateful few-time scheme with on-chain index enforcement. The launchpad did neither.

### 7.6 Found while writing this up: not fixed, not reviewed by anyone else

**N-1 (my rating: medium). A transfer signed to a root already retired on the same token can never execute, and it burns the key.**

- `_install` refuses a commitment that was ever installed on that token, and `vaultTransfer` verifies the signature before it installs. The repository's own test `test_RevertTransferToPreviouslyRetiredRoot` shows that a validly signed transfer to a retired root reverts.
- Every root a token has held is public in its `Vaulted` and `VaultTransferred` events.
- So a counterparty can hand the holder, as "their" root, one that the token held earlier. The holder signs. The transaction reverts for good, the signature is public, and the journal marks the key spent. The token is stuck unless the holder overrides the journal and signs a second message, which is the double-signature condition of Q-1 with the counterparty watching.
- The CLI refuses only the token's current root (`client/bin/hashvault.mjs`, line 444). Neither the CLI nor the page reads `commitmentUsed` before signing (no occurrence under `client/` or `web/`).
- It needs the holder to accept a root from a hostile counterparty. An outsider cannot cause it.
- **Remedy.** Before signing a transfer, read `commitmentUsed(commitmentFor(tokenId, newRoot))` and refuse when it is true. That check cannot be raced: only the holder's own key can install a commitment on a vaulted token.

**Errors in the repository's documents.** None changes a test result or a figure.

- `docs/SECURITY.md` says a forger needs a digest whose every digit is at least the per-chain **maximum** of the two signed digits. It is the **minimum**: a signature reveals the chain value at its digit's position, and anyone can hash forward from the lower of the two. The cost figures it quotes were computed with the minimum.
- `docs/REVIEW.md` gives the runtime size of `HashVault721` as 16,364 bytes. That number is the margin under the 24,576-byte limit. The runtime is 8,212 bytes in my build.
- `docs/REVIEW.md` and `e05-repair/vault-rules` count 49 adversarial tests by counting six invariants separately. Forge reports the invariant suite as one test, so it prints 44. The total of 183 is unaffected.
- `docs/REVIEW.md` says 1 of 2,560 invariant handler calls reverted. My run shows 2, both in the handler's `attackReinstallRoot`. The invariants hold; nobody has explained the reverts.

### 7.7 Using it

From the repository root, with Foundry and Node 20 or later, offline:

```sh
forge build --sizes && forge test && forge fmt --check
node --test client/test/*.test.mjs client/cli-test/*.test.mjs web/test/*.test.mjs
node client/scripts/gen-vectors.mjs --check
```

`README.md` walks through `init`, `create-collection`, `mint`, `transfer --self`, `receive`, `transfer --to-root`, `unvault` and `export`. Every command prints calldata. Deploying `HashVaultLaunchpad` is the first step and was not done here.

## 8. What is missing or unverified

**In the audit**

- No real browser ran the QubitCats client and no transaction was sent. Client behaviour comes from executing or reading the bundle in Node with shims.
- The frontend assets were fetched during the audit. Nothing establishes that the same bytes were served earlier, or will be later.
- Source identity rests on Sourcify's exact match and byte comparison. One item compiled the verified sources locally for tests; none rebuilt the deployment bytes independently.
- One on-chain signed transition (token 8382) and one sale (token 5713) were examined. Whether any holder has already signed twice or reused a root across tokens was not checked.
- Q-1 has no end-to-end on-chain demonstration: the double signature is shown in the client, the cost by computation and a C reimplementation, each separately.
- The security argument is heuristic. Nobody has published an analysis of this exact construction.
- The Bitcoin comparison in the claim was not examined.

**In the launchpad**

- Not deployed, not published, no address, no live site.
- No independent audit. `docs/REVIEW.md` was written by a worker of this goal.
- Slither was run once, by `e04-launchpad/collection`, before the repair: no high-severity result, one medium (an uninitialised local in `WotsLib`). It was not rerun on the final code. No Aderyn, no symbolic or formal check of the assembly in `WotsLib.chain`.
- No real browser, wallet or chain: the page and CLI were tested against stubs and local Foundry.
- Gas figures in `docs/REVIEW.md` (about 163,000 for one verification, 250,000 to 275,000 for a vault action) were measured before the repair and not re-measured; the test ceilings still pass.
- N-1 is open. F-3 to F-6 are open and accepted.
- The CLI has no stale-lock recovery test and no Windows file-lock test (`e04-launchpad/client-core`).
- Whether the hardened tweaks actually satisfy the cited theorems was not analysed. They follow the reuse conditions the audit listed; that is all.

## 9. Evidence index

Results, cited as `batch/item`:

| Result | Used for |
|---|---|
| `deployment-evidence/market-contract` | Addresses, code hashes, Sourcify match, site wiring |
| `signing-client/key-lifecycle` | Key derivation, wallet separation |
| `quantum-model/security-assumptions` | Threat model, three layers, Shor and Grover |
| `vault-review/custody` | Every custody transition; no admin path; token 7169 |
| `vault-review/one-time-verifier` | Scheme, signed fields, single use; token 8382 vector and replay |
| `vault-review/market-settlement` | `buy` checks no signature; token 5713 sale |
| `e02-crypto-basis/construction` | Independent recomputation of the token 8382 vector; first crypto assessment |
| `e02-client-state/single-use-state` | Web Lock signing mutex; modelled state machine |
| `e02-purchase-authority/payer-boundary` | 10 Foundry tests on purchase authority; `QSweep` |
| `e03-domain-compatibility/domain-encoding` | Client and contract encodings equal; 4 Foundry tests |
| `e03-client-journal/record-lifecycle` | Executed client lifecycle; Q-1, Q-5, Q-6 |
| `e03-crypto-conclusion/qualified-claim` | Mapping to published theorems; defensible wording |
| `e04-double-sign-cost/forgery-cost` | Forgery cost after two signatures |
| `e04-launchpad/foundation`, `/collection`, `/factory`, `/client-core`, `/client-vectors`, `/client-cli`, `/adversarial`, `/web`, `/release` | The launchpad's first nine targets |
| `e05-repair/client-guarded-mint`, `/web-guarded-mint`, `/vault-rules`, `/release-docs` | Closing F-1 and F-2; final documents and counts |

External sources those results name:

- Verified source: `https://sourcify.dev/server/v2/contract/1/0x3fE0AcebC6dF928BC480f1a24811c4c216b95A59?fields=all` and the same URL for `0x0bFC8ed3a00B5dC4f8c0fD781d5FfD90Da0a333e`.
- Block and transactions: `https://eth.blockscout.com/api/v2/blocks/26572324` and `https://eth.blockscout.com/api/v2/transactions/<hash>` for the hashes above.
- Public Ethereum RPC endpoints named by the workers: `eth.drpc.org`, `eth-mainnet.public.blastapi.io`, `rpc.mevblocker.io`, `ethereum-rpc.publicnode.com`.
- Site assets: `https://qubitcats.com/`, `/llms.txt`, `/assets/index-CjoFxyxQ.js`, `/assets/Market-CAY9yTFB.js`, `/assets/buy-DS01dVGI.js`, `/assets/Vault-i9V3rFb9.js`.
- Literature: RFC 8391; IACR ePrint 2019/1086 (SPHINCS+ framework) and 2022/346 (WOTS-TW), read from web.archive.org copies; Shor (arXiv quant-ph/9508027); Grover (arXiv quant-ph/9605043); NIST FIPS 202 and SP 800-208.
