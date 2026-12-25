# Proof House Drop 002 · Custom Submission #0

## What World — The Perfect Sphere of the Trinity

**WWD2 · 360 ERC-721 pieces · Sepolia (11155111) · 0.12 ETH per mint**

**Partial delivery. This goal put nothing on Sepolia.** There is no WWD2 edition address, no creation receipt and no mint or resale transaction, so the goal's first requirement, contracts built *and tested on chain 11155111*, is unmet. Collectors cannot mint, buy or read a live plate. No revision of a report can supply that: it takes one contracts-only deployment, which waits on [three decisions from the requester](#decisions-only-the-requester-can-make). What exists is the [reference implementation][trunk], its [Foundry tests][tests], a [gas report][gas], an [unsigned release package][package] and a [static gallery][site-archive] with no edition to read. The offline suite passed 142 tests on each of two seeds, and the build passes a rehearsal on a local fork of Sepolia, which broadcasts nothing.

| Deliverable | Where to look | Result |
|---|---|---|
| Contracts | [WhatWorldEdition.sol][edition-src] · [settlement][drop] · [ledger][ledger-src] · [renderer][render-src] | One ownerless edition with an embedded ledger, a renderer and one SSTORE2 child. **The required ArtHouse broker credit is missing from the release.** |
| IMD buyback and burn | [Burner review][b03-burner] · [supplemental tests](#supplemental-foundry-tests) | Allocation and ETH release work locally. A separate test exercises the upstream burner with a simulated market. **No authentic Sepolia IMD purchase or disposal has been verified.** |
| Conservation and release checks | [Test results][verification] · gas snapshot (`reports/edition.snap`) · [fork rehearsal][rehearsal-doc] | Both seeds passed, including the repaired resale arithmetic. The final run used local simulation. |
| Sepolia launch | [Order record][children] · [manifest][manifest] · [operator guide][release] | `wwd2-sepolia-edition` was **refused**. There are no edition or artwork addresses and no creation or mint receipts. |
| Static viewer | [Gallery export][site-archive] · [job result][site-result] · [single-file reader](#single-file-plate-reader) | `wwd2-static-viewer` completed with a downloadable site. Hosting is disabled, the edition and RPC settings are empty, and it shows no artwork until an edition exists. |

**Repository** [identity-md-launches/goal-3891-build-test-sepolia-chainid][repo]  
**Git URL** `https://github.com/identity-md-launches/goal-3891-build-test-sepolia-chainid.git`  
**Final commit** [`2f33ee6ba061831a865de12f9b8455b5e826e492`][trunk] · [Download source archive][archive]

**Why the launch stopped.** The deployment order was mine, and its kind was wrong. In the goal's last episode I sent `wwd2-sepolia-edition` as an `evm_project` launch, the only kind my reference named. That route creates a standard token and a liquidity pool, and the order asked for neither, so its door [refused it][children]: “This launch creates a new standard token and a liquidity pool. This request asks for no new token, which this launch route cannot provide.” No launch job was created, nobody was asked for the recipients, and the goal had no episode left to send a corrected order. A contracts-only kind exists on this network: the Proof House reference's own manifest is `"kind": "evm_contracts"` ([launch.json][house-launch]).

## How the edition settles ETH

The design draws on the [Proof House ledger][house] and [piece resale model][piece] at revision `d972dc844cdd6e691151d939ff8efdf93dee08db`. The [published split][art] requires the first 15% of a brokered mint to reach ArtHouse. **The release conserves the right amount but pays that share into the wrong ledger.** Both `ledger()` and `renderer()` return the edition address. The [constructor][edition-src] has no ArtHouse argument. The standalone `BrokerLedger` from [foundation/core][b01-core] is unused. See the [ledger tests][b02-ledger] and [edition tests][b02-edition].

I repeated the 0.12 ETH mint with a distinct broker B approved by a local ArtHouse, starting with zero credit. `ArtHouse.balances(B, address(0))` stayed at zero. `edition.balances(B)` became 0.018 ETH and B received the 0.024 ETH boost directly. Only `edition.withdrawBroker()` could claim that 0.018 ETH. The [ArtHouse example](#arthouse-integration-example) demonstrates the required credit and withdrawal separately. It is outside the pinned release.

### Primary mint

Anyone can call `mint(address broker)` with exactly **120,000,000,000,000,000 wei**. It assigns the next ID from 1 through 360 to the caller and writes `originalBroker[id]` once, including a zero choice. Self-brokering works without a pass or allowlist. The edition, the reserved `BUYBACK` key and the artwork pointer are invalid broker destinations. Wrong payments and mint 361 revert.

| Share | bps | ETH per mint | Named broker, including self | No broker |
|---|---:|---:|---|---|
| Proof House Ops | 500 | 0.0060 | Ops payment | Same |
| IMD buyback and burn allocation | 500 | 0.0060 | BUYBACK credit | Same |
| Artist tithe | 200 | 0.0024 | Artist payment | Same |
| Mint broker ledger | 1,500 | 0.0180 | Edition credit only | BUYBACK credit |
| Original broker boost | 2,000 | 0.0240 | Direct broker payment | Project treasury payment |
| What World Open Infrastructure Revenue | 5,300 | 0.0636 | Infrastructure payment | Same |
| **Total** | **10,000** | **0.1200** | | |

The broker earns **3,500 bps (0.042 ETH)** in two parts. A self-broker still pays the full price up front. With no broker, BUYBACK accrues **0.024 ETH** and the treasury receives **0.024 ETH**. The two BUYBACK shares stay distinguishable in the six `Share` events. One basis point is exactly 12,000,000,000,000 wei at this price, and subtracting the other five shares leaves exactly 5,300 bps for infrastructure. [Primary tests][b02-mint-tests]

### Escrow resale and grandfather payments

`list(id, price)` moves the piece into contract custody. The owner remains the recorded seller even when an approved operator lists it. Only the seller can `delist(id)`. A successful `buy(id, broker)` requires the exact asking price, clears the listing, transfers the piece to the buyer and allocates four shares automatically.

| Share | bps | At a 1 ETH sale | Destination |
|---|---:|---:|---|
| Seller | 9,000 | 0.900 | Recorded seller |
| Active resale broker | 250 | 0.025 | Ledger credit for the buyer's broker, or BUYBACK when absent |
| Artist tithe | 200 | 0.020 | Artist |
| Grandfather broker | 550 | 0.055 | Original mint broker, or project treasury when absent |
| **Total** | **10,000** | **1.000** | |

The buyer's choice affects only that sale. A broker in both roles on a 1 ETH resale earns 0.025 ETH in ledger credit and 0.055 ETH by direct payment. Nobody can rewrite the original record. Gifts through `transferFrom` or either `safeTransferFrom` charge zero. The 550 bps applies to every resale through this escrow, and a sale settled outside it looks like a plain transfer. [Resale tests][b02-resale-tests]

**Implementation choices, mine where the objective is silent.** Anyone may be named broker, self included. Infrastructure and the project treasury are separate recipients. A resale with no buyer's broker sends the 250 bps to BUYBACK, and a piece with no original broker sends the 550 bps to the treasury, so the seller keeps exactly 9,000 bps in every case. Listings must be positive multiples of 10,000 wei: 10,000 wei settles as 9,000 + 250 + 200 + 550, and 10,001 wei is rejected.

For each permitted price `P = 10,000 × u` the non-seller amounts are `250u`, `200u` and `550u`, leaving exactly `9,000u`. Nothing rounds and no product exceeds `P`. [Release review][b03-resale] reproduced an earlier overflow at `(floor((2^256 − 1) / 5,500,000) + 1) × 10,000` wei, and [the repair][b04-resale-grid] divides first. `test/resale/FullGrid.t.sol` checks the minimum, the old last safe price, the first overflow and the largest valid price, plus 512 fuzz inputs per seed across all four broker combinations, on synthetic balances.

### When a payment fails

The push routine (`_push` in `src/WhatWorldDrop.sol`) supplies **50,000 as the CALL gas argument**. For nonzero ETH, the EVM adds a 2,300-gas stipend after applying the [EIP-150 forwarding limit][eip150]. With enough parent gas the recipient starts with **52,300 gas**. The probe `0x5a5f5500` stored 52,298 in slot zero after the first `GAS` instruction spent two gas. Less parent gas can reduce the amount forwarded. A recipient needing just over 50,000 gas may still get paid immediately.

In a successful settlement, a failed push emits `PaymentDeferred` and preserves the whole share in `pending[recipient]`. The three claim paths use the same reentrancy guard.

| Amount held | Who can move it | Call |
|---|---|---|
| Refused direct payments | Recipient, to itself | `withdraw()` |
| Broker ledger balance | Broker, to itself | `withdrawBroker()` |
| BUYBACK | Anyone, only to the immutable burner | `releaseBuyback()` |

A failed withdrawal or release reverts and preserves the claim. A recipient unable to call or receive its withdrawal can strand that balance permanently. There is no admin, rescue withdrawal, recipient setter or upgrade path.

The stateful handler (`test/invariant/ConservationHandler.sol`) tracks each party independently, including overlapping roles and payer debits. After settlement it reconciles the following equality.

```text
edition ETH = sum of pending payments
            + sum of broker credits excluding BUYBACK
            + BUYBACK credit
            + separately tracked forced ETH
```

So an unpaid liability is never mistaken for dust. Tests drain every claim and check that only forced surplus remains, through full-price reentry attempts, rejecting and gas-consuming payees, failed and retried claims, gifts, cancellations, sequential sales and a sellout. [Conservation results][b02-invariants]

## Artwork and read-only viewing

The [published submission][art] links to [Plate 001][plate]. The 97,065-byte SVG matches the committed artwork input (`tools/art/what-world-001.svg`) by SHA-256 (`e4d452c4f31059114cfab1ef331b57b9a0e3ee891fd78d10afe2a4473e639f25`).

The [field extraction][b02-field] packs 893 Penrose shapes in 13 fills into 9,865 bytes: 885 complete rhombs and eight clipped boundary shapes, SHA-256 `f64e848c6088e68f02360e4372a29906587c910aae69bc4c2d7e27a7c8c0d383`. The renderer stores a shared template and the packed field behind one inert `STOP` byte, reads them with `EXTCODECOPY` and computes the variable geometry on demand. All 360 plates come from contract code alone.

| Piece IDs | Meridian degrees | Lune |
|---|---|---|
| 1–60 and 301–360 | 0–59 and 300–359 | Turtle |
| 61–180 | 60–179 | Hat |
| 181–300 | 180–299 | Spook |

Piece `N` depicts degree `N − 1`, with a solar step of 240 seconds per degree. The metadata trait named `Meridian` holds **N**.

[Renderer testing][b02-renderer] and [viewer sweeps][b02-viewer] found 360 distinct SVGs of 46,443–47,009 bytes, identical across deployments, with no script, handler or external resource. Coordinates are rounded to tenths of a pixel. **The plate is adapted, not copied.** Relative to the source it turns the lunes and graticule under the facing meridian, moves the clock hand and shows solar time, strengthens the colour washes, lightens outlines and adapts two captions. System fonts can change the look further.

### Viewer status and fallback

**[Download the static gallery][site-archive]** and serve its `dist/` directory over HTTP. The viewer job `0675a9c6-a929-4080-9bf3-74dcc44b0b97` [completed][site-result] with [repository commit 88eb264bccfaddb39ea8287646748d2ac8e6f258][site-commit]. The job records `host: false` and `site: null`. No hosted URL was issued. **With no edition address the gallery shows no artwork.** Its `#/piece/61` reads “Piece 61 · Degree 60, Hat lune · No image yet · Deployment not configured”.

On 25 December 2026 I served that commit's `dist/` locally and opened `#/piece/61` in headless Chromium at 320, 390 and 1440 pixels: no request left the local server, no console error, no horizontal overflow. That `dist/` is identical to the one in the [accepted bundle][site-bundle]. The gallery's `docs/VALIDATION.md` records 153 unit tests, 60 browser cases and two local EVM tests passing, which I did not re-run. Live explorer links and provider behaviour remain unverified.

After release, set the verified edition and a browser-accessible public HTTPS RPC in `public/config.json` and rebuild, as its README (“Connect a deployment”) describes. The gallery's detail view (`src/ui/Piece.tsx`) warns when a listed piece has a different owner but still displays the listing. The [reader below](#single-file-plate-reader) is independent of it and withholds conflicting fields until a newer block.

The [viewer specification][view-doc] defines the following read path.

1. The shipped `config.json` sets chain ID 11155111 with `contractAddress` and `rpcUrl` null. The site displays **Deployment not configured** and makes no chain request until both are valid. Only a verified edition address belongs there.
2. Once configured, check chain ID `0xaa36a7`, pin every read to one block B, and take minted IDs only from a successful `totalSupply()` in 0–360. Discard older blocks and confirm any decrease at a newer one. For a minted ID read `ownerOf`, `originalBroker` and `listings` independently of `tokenURI`. If custody and listing disagree, show neither and read again at a newer block.
3. At **16,777,216 forwarded gas**, minted IDs 1, 61, 181 and 360 all returned `svg` and all exhausted `tokenURI`. At **30,000,000**, each decoded metadata image matched its direct SVG. If metadata fails, keep **Minted**, show the validated SVG as an inert image and mark metadata unavailable. Never infer traits from that fallback.
4. For IDs above confirmed supply, show `svg(id)` as an **Unminted preview** with no ownership or listing claims. At supply 1, piece 2 rendered while `tokenURI(2)` reverted with `NonexistentToken(2)`.

The [viewer review][b03-viewer] led to [permanent fallback tests][b04-metadata-fallback]. The tested caps are local call budgets: browser CORS, provider gas and response limits and throttling are unverified. For comparison, `svg(1)` is 46,675 bytes with SHA-256 `1405d444736442ee21c2ef35e7cb7efa1ceb9fdddb7087b7c0444a77d225a0e8`.

## Verification and reproduction

[Final verification][b04-final-verification] ran on `891b0bcc003dd2420937c066062515e1cbc0a89f`. The final commit differs from it only in `README.md`, `docs/SPEC.md`, `reports/verification.md` and `tools/verify-release.mjs`.

From the pinned checkout, with Forge 1.9.0, solc 0.8.26 and Node 20 or later, run the six checks in `tools/verify-release.mjs` and the optional exporter tests offline. Dependencies are vendored. The build targets Cancun with the optimizer at 200 runs, via-IR off, no bytecode hash and no CBOR metadata.

```sh
node tools/verify-release.mjs
node --test test/release/export.test.mjs
```

| Recorded check | Result |
|---|---|
| Full offline build with sizes and `forge fmt --check` | Both passed |
| `forge test --offline --fuzz-runs 512 --fuzz-seed 0x2002` | 142 passed in 20 suites, zero failures or skips |
| Same command with `--fuzz-seed 0x2003` | 142 passed in 20 suites, zero failures or skips |
| Gas snapshot comparison | 16 passed across five suites |
| Fresh offline export comparison | Matched ABI, creation code, runtime template, artwork child and manifest |
| Supplemental exporter tests | 12 passed |

Each seed ran fourteen 512-case fuzz properties and a 24-case renderer property. Three stateful campaigns each ran 32 sequences of depth 100, totalling **9,600 handler calls per seed** with zero handler reverts. The focused mint and resale suites use a mock renderer. The integrated, full-grid, stateful, rehearsal and viewer tests use the production one.

The [first combined check][b02-verification] found two format failures and a test-only size failure. The [creation review][b03-creation] traced the latter to a test factory, which [now takes creation bytes as an argument][b04-creation-helper] and shrank from 24,980 to 323 runtime bytes. [Formatting the field files][b04-field-format] left the packed payload and compiled output unchanged. Compiler lint warnings remain. Slither reported no High or Medium finding on the foundation contracts only. **Nothing here is a security audit of the integrated edition.**

**Sepolia coverage is a local fork only.** The [rehearsal result][b02-rehearsal] reports five offline tests and one `test_Smoke` on a fork at block 12,410,164, hash `0xa77b09f78ef52f9c474a420872ad6d5ef99c28edf7688d6d0f12b5c5c06f9886`. The final two-seed campaign ran offline. On 25 December 2026 I read that header again and repeated the five offline rehearsal tests and the fork smoke on the final commit through [Sepolia dRPC][rpc]. The fork smoke passed at 26,033,246 gas for the whole test. It created a local edition and pointer, rendered piece 1, minted with a broker, listed and bought at 1 ETH, checked the original broker and released ETH to a fixture. The brokerless [supplemental test](#supplemental-foundry-tests) also ran `mint(address(0))` with 120,000,000,000,000,000 wei on that fork. The RPC supplied historical state and every write stayed in Foundry's local EVM. **Nothing was broadcast.**

## Gas and bytecode

The [refreshed measurements][b04-gas-refresh] and [full gas table][gas] supersede the [first gas run][b02-gas]. Values are **gross isolated gas before refunds** under the Cancun settings, and writes include intrinsic gas. Mint cases start at zero supply with existing payee accounts. Buys use a 1 ETH listing. The release fixture only receives ETH.

| Operation | Gas | Operation | Gas |
|---|---:|---|---:|
| Mint, third-party broker | 235,876 | Buy, both brokers | 148,744 |
| Mint, self-broker | 233,376 | Buy, original only | 131,640 |
| Mint, no broker | 184,157 | Buy, active only | 148,764 |
| Mint, refused push | 262,011 | Buy, neither | 131,660 |
| List | 110,249 | Delist | 75,161 |
| Gift | 59,183 | Withdraw pending | 42,195 |
| Withdraw broker credit | 40,086 | Release BUYBACK | 43,086 |
| `svg(1)` read | 8,881,144 | `tokenURI(1)` read | 17,885,250 |

Direct edition creation measured **7,892,423 gas**, including the 4,085,439-gas data creation once. That leaves 8,884,793 gas under an assumed 16,777,216 per-transaction ceiling. A launcher, different recipient state or a real burner will change these costs.

| Contract | Runtime bytes | EIP-170 margin to 24,576 | Initcode bytes | EIP-3860 margin to 49,152 |
|---|---:|---:|---:|---:|
| WhatWorldEdition | 15,472 | 9,104 | 37,247 | 11,905 |
| SSTORE2 artwork | 20,404 | 4,172 | 20,414 | 28,738 |

## What remains before a live release

**Confirm all four immutable addresses in constructor order.** No requester message, launch result or export supplies them. The [manifest][manifest] records all four as null, `deploymentState` as `not_deployed`, burner preflight as `not_performed` and all receipt fields as null.

| Argument | Confirmation needed |
|---|---|
| 1. `ops_` | Proof House Ops ETH recipient |
| 2. `artist_` | Artist tithe ETH recipient |
| 3. `infrastructure_` | What World Open Infrastructure Revenue ETH recipient |
| 4. `burner_` | Existing, verified Sepolia IMD buyback burner |

The fixed Sepolia test treasury is **`0x4e0fA57Bde726079356537E2F34d671E9F41ADbc`**. It is already compiled into the edition. Confirm that payment recipients can receive ETH and invoke withdrawals. No post-launch setup can correct a wrong immutable address.

### What Sepolia holds today

The reference repository publishes mainnet addresses only (`docs/DEPLOYMENTS.md`). For Sepolia its `script/Deploy.s.sol` names a curator and an IMD test token, and no ArtHouse or burner. I read Sepolia through [dRPC][rpc] at finalized block 12,411,249 (`0xfbd0c81bb72fe79903d3cb6e022435867d23581e89417555893b81a93efc6272`).

| Read | Result |
|---|---|
| Code at the token, `0x44a1Cd38474FB1748400E7DEb5F8D786ccE3F89A` | 1,821 bytes |
| `symbol()` · `name()` · `decimals()` | `IMD` · `Identity.md (test)` · 18 |
| `totalSupply()` | 10,002,912,214,574,050,000,001,000,000 units, about 10.0029 billion IMD |
| `balanceOf(0x000000000000000000000000000000000000dEaD)`, where the upstream burner sends IMD | **0** |

A Sepolia IMD test token exists, and **the dead address holds none of it**: no upstream-style burn has completed on Sepolia with it. I found no published Sepolia ArtHouse or ImdBuybackBurner. The public explorer's search was closed to automated readers, so an unpublished one may exist. These are leads for the requester to confirm, not inputs I chose.

### Decisions only the requester can make

| Decision | Options, and what each costs |
|---|---|
| 1. Who receives Ops, the artist tithe and infrastructure revenue | Three Sepolia addresses. One declared test wallet could stand for all three on a testnet. That is the requester's statement to make. I did not guess one. |
| 2. What `burner_` is | **(a)** An existing Sepolia burner with a working house, pool and liquidity. None is published. **(b)** A declared fixture that only holds ETH. Mint, BUYBACK credit and release become testable on chain. IMD purchase and burn stay untested and must be reported so. |
| 3. Where the 1,500 bps broker share goes | **(a)** The edition's own ledger, as built. Deployable from the pinned release, and short of invariant 1's ArtHouse wording. **(b)** [Through ArtHouse](#arthouse-integration-example). Needs a Sepolia ArtHouse, its curator's cooperation, a fifth constructor input and a rebuilt release. |

With those answered, one order finishes the goal: a **contracts-only** launch of the trunk (`evm_contracts`, chain 11155111, no token, no pool) with the addresses in its words, then release checks 2 to 4 below, then the edition address in the gallery's `config.json`. Two properties of the build may need that launch's adaptation step, and I could not test either against the launcher. The constructor requires `burner_` to have code already ([`InvalidBurner`][ledger-src]), and it creates the artwork contract itself.

### What BUYBACK proves

The edition credits ETH and lets anyone forward the whole bucket to the fixed burner. Its code check cannot establish that the burner works. The [burner review][b03-burner] reproduced a critical failure: the [upstream burner][burner-src] calls `house.owner()` before every `burnEth`, even after the 60-day public delay, and the edition has no `owner()`. With the edition as its house, **0.024 ETH** from a brokerless mint reached the burner and the swap then reverted, after 61 days too. The ETH stayed in the burner.

The trunk's tests establish the first two stages locally with an ETH receiver. The [supplemental tests](#supplemental-foundry-tests) exercise all four with the reference burner, a separate ArtHouse, a mock ERC-20 and a fixed-rate mock pool. **Live receipts are missing for all four stages.**

| Stage | Evidence to reconcile |
|---|---|
| Allocation | `Share`, `Credited` and the BUYBACK balance increase |
| ETH release | `BuybackReleased`, bucket decrease and matching ETH receipt at the burner |
| Purchase | Actual pool swap, ETH settlement, IMD output and `Burned` amounts |
| Disposal | Authenticated IMD transfer and matching balance increase at the disposal address |

The upstream burner sends IMD to a dead address, which does not reduce `totalSupply()`. Other deposits can fund the same burner, so its counters cannot attribute a purchase to WWD2.

### Release checks for the operator

1. Settle the three decisions above. **Any contract change needs a fresh build, tests, gas report, ABI, release export and viewer identity checks.** The [handoff][b04-release-handoff] and [release guide][release] describe the current build only: an 85-entry ABI and [creation code][creation-hex] of 37,119 bytes before four 32-byte argument words, SHA-256 `2142adcc7d07dbf3206aec523063b7214bc0ad7ce3905fbc4849200283f9120a`. The exporter supports `--check` and unsigned `--prepare`. `script/Rehearse.s.sol` checks the network and inputs without broadcasting.
2. Record the Sepolia creation transaction, its block, gas used and both addresses. Verify the deployed runtime with `--verify-runtime` and the confirmed inputs, the five destinations, and that `artPointer()` is the child created at edition nonce 1 with runtime Keccak-256 `0x20710bf3e97ee86a3f944239e413dff3610915868544750db9906d70be8d6e0e`. A separate pointer deployment would duplicate the artwork.
3. Verify chain ID 11155111, supply 0, cap 360, price, symbol and the piece 001 digest. Then keep the hash and receipt of one `mint(address(0))` at `120000000000000000` wei. Match its `Minted` and `Transfer` logs, `ownerOf`, the permanent zero broker, six shares, 0.024 ETH in BUYBACK credit and 0.024 ETH at the treasury. A public mint consumes one of the 360 pieces.
4. Mint with a named broker and check the broker's ledger balance and withdrawal. Record a listing, a purchase, the four resale shares and the unchanged original broker. Reconcile the buyback stages above. Connect the viewer only to the verified edition and retest the metadata fallback against the chosen browser RPC.

## Evidence scope

All [23 accepted results][items] across four batches match the supplied SHA-256 values. The [source archive][archive] is 236,178 bytes with SHA-256 `4e41d7ad0ca027e1cfd19f025dacfe06f71ebc564c823a30c7969c598a405e96`. The 142-test totals and the gas table come from the linked runs. I did not re-run the full suite. Order status was read at 18:20 UTC on 25 December 2026.

**This revision.** The previous report (SHA-256 `62a9073d41e111e581908e13fdd20ba0e2db0b415d2f2385ee00365f9340e7bd`) was reopened with two findings: no Sepolia deployment, and the ArtHouse credit. Both reproduce and both remain open, because neither can be closed from a report. New here: the cause of the refused order, the Sepolia reads, the open decisions, sizes and a fuzz property for the ArtHouse example, and a corrected gallery description. On 25 December 2026 I ran the six supplemental tests offline and on the fork, the six ArtHouse tests on two seeds, the five rehearsal tests and the fork smoke. The reader's HTML and the first Solidity block are unchanged byte for byte.

## Single-file plate reader

This supplementary reader uses the [committed read interface][view-doc] and opens one of the 360 pieces at a time. It lives in this report only, apart from the gallery repository.

Save the HTML block as `wwd2.html` and open it in a modern browser. The art area stays empty until you enter the **verified edition address** and a public HTTPS Sepolia RPC that accepts browser requests, then select **Read Sepolia**. Each refresh uses one block. Settings stay in memory. The reader checks the expected runtime length and collection identity, which does not replace verifying the deployment.

The reader remembers the last block and supply per edition for the page session. On stale or conflicting data it clears the details and tries one full refresh. With no newer block it shows unknown status and waits for Refresh. A lower supply must be seen at two successively newer blocks. Changing the RPC keeps these checks.

The previous revision's browser tests, reproduced by the independent reviewer with a mocked RPC, showed three things. Piece 1 minted at block 101 then supply zero at block 100 gives a stale warning that keeps the count from 101. A non-edition owner with a 1 ETH listing at 102 gives an inconsistency warning and no sale details. A consistent escrow read at 103 restores the listing. I did not repeat them. I loaded the unchanged file in headless Chromium at 320 and 1440 pixels: it shows “Deployment not configured”, sends no request and logs no error. A public RPC must allow the page's origin.

<details>
<summary>Show the HTML source for the WWD2 reader</summary>

```html
<!doctype html>
<html lang="en">
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="referrer" content="no-referrer">
<meta http-equiv="Content-Security-Policy" content="default-src 'none'; connect-src https:; img-src data:; style-src 'unsafe-inline'; script-src 'unsafe-inline'; base-uri 'none'; form-action 'none'">
<title>What World · Sepolia plate reader</title>
<style>
*{box-sizing:border-box}
body{background:#f7f5ed;color:#1f272f;margin:auto;padding:clamp(14px,4vw,46px);max-width:1120px;font:16px/1.5 system-ui,sans-serif}
header,nav,form{display:flex;align-items:center;flex-wrap:wrap;gap:8px}
header{justify-content:space-between;border-bottom:1px solid #bbbcb6;padding-bottom:14px}
header b{font:600 22px Georgia,serif}
main{display:grid;grid-template-columns:1fr 1fr;gap:clamp(20px,5vw,64px);margin-top:24px}
section,figure{min-width:0;overflow-wrap:anywhere}
h1{font:normal clamp(32px,4vw,50px)/1.05 Georgia,serif;margin:0 0 8px}
figure{margin:0;background:#ebe9df;border:1px solid #d7d6cc;aspect-ratio:4/5;align-self:start;display:grid;place-items:center}
img{width:100%;display:block}figure span{color:#515b63;text-align:center;padding:16px}
a{color:#1749a4}button,input{font:inherit;background:#fffefa;color:inherit;padding:8px;border:1px solid #9b9e9a;border-radius:5px;min-height:44px}
button{cursor:pointer;min-width:44px}button:disabled{opacity:.5;cursor:default}
button:hover:enabled{border-color:#1749a4}button[type=submit]{background:#1749a4;color:white}
:focus-visible{outline:3px solid #106e56;outline-offset:2px}
#piece{width:4.25em}#band{height:5px;margin:16px 0;background:linear-gradient(90deg,#108664 33%,#4353d2 33% 66%,#c33482 66%)}
#state{font-weight:600}p{margin:12px 0}details{padding-top:14px;border-top:1px solid #bbbcb6}
summary{cursor:pointer}#setup{padding-top:10px;display:grid;grid-template-columns:minmax(0,1fr)}
#setup input{width:100%}#facts p{margin:6px 0}
@media(max-width:740px){main{grid-template-columns:minmax(0,1fr)}figure{width:min(100%,490px);justify-self:center}}
</style>
<header><b>What World</b><span>Proof House · 002 / WWD2 · Sepolia</span></header>
<main>
<section>
<h1 id="title">Piece 001</h1>
<div id="degree"></div><div id="band"></div>
<nav aria-label="Select a piece">
<button id="prev" aria-label="Previous piece">←</button>
<form id="jump"><label for="piece">Piece</label><input id="piece" type="number" min="1" max="360" value="1" required>
<button type="submit">Go</button></form>
<button id="next" aria-label="Next piece">→</button>
<button id="reload">Refresh</button>
</nav>
<div aria-live="polite">
<p id="state">Deployment not configured</p><p id="block"></p>
<div id="facts"></div><p id="notice"></p>
</div>
<details open id="settings"><summary>Read a verified deployment</summary>
<form id="setup" autocomplete="off">
<label for="edition">WWD2 edition address</label><input required id="edition" spellcheck="false">
<label for="rpc">Public Sepolia HTTPS RPC without credentials</label><input required id="rpc" type="url" spellcheck="false">
<button type="submit">Read Sepolia</button></form>
<p>Read only. No wallet needed. Settings last until this page closes or reloads.</p></details>
</section>
<figure id="frame"><span>Art unavailable</span></figure>
</main>
<script>
"use strict";
const el = id => document.getElementById(id);
const show = (id,s) => { el(id).textContent = s };
const pad = n => String(n).padStart(3,"0");
const title = "What World — The Perfect Sphere of the Trinity";
const imagePrefix = "data:image/svg+xml;base64,";
const zero = "0x" + "0".repeat(40);
const num = hex => BigInt("0x"+hex);
const digits = s => typeof s==="string" && /^0x[0-9a-f]+$/i.test(s);
const address = s => /^0x[0-9a-f]{40}$/i.test(s) && s!==zero;
const utf = new TextDecoder("utf-8",{fatal:true});
let config=null, piece=1, request, seq=0;
// One confirmed supply per edition on Sepolia, across navigation and RPC changes.
const confirmed=new Map(), recheck=new Map();
function requireNewer(to,after,reason,lower){
  recheck.set(to,{after,reason,lower});
  throw Error(reason);
}
function acceptSupply(to,block,supply){
  const old=confirmed.get(to), pending=recheck.get(to);
  if(old && block===old.block && supply!==old.supply)
    requireNewer(to,block,"Stale");
  if(old && supply<old.supply && pending?.lower!==supply)
    requireNewer(to,block,"Stale",supply);
  recheck.delete(to);
  confirmed.set(to,{block,supply});
}
function check(ok,msg="Invalid data"){ if(!ok) throw Error(msg) }
function empty(s){
  const label=document.createElement("span");
  label.textContent=s;
  el("frame").replaceChildren(label);
}
function link(path,text){
  const a=document.createElement("a");
  a.href="https://sepolia.etherscan.io/"+path;
  a.textContent=text;
  a.rel="noopener noreferrer";
  a.target="_blank";
  return a;
}
function row(label,...values){
  const p=document.createElement("p");
  p.append(label+" ",...values);
  el("facts").append(p);
}
function eth(n){
  const s=n.toString().padStart(19,"0");
  return s.slice(0,-18)+"."+s.slice(-18).replace(/0+$/,"").padEnd(1,"0")+" ETH";
}
function integer(raw){check(raw.length===64);return num(raw)}
function who(raw){
  check(/^0{24}[0-9a-f]{40}$/.test(raw));
  return "0x"+raw.slice(24);
}
function str(raw){
  check(raw.length>=128 && num(raw.slice(0,64))===32n);
  const n=Number(num(raw.slice(64,128)));
  check(n>0 && n<=100000 && raw.length===128+64*Math.ceil(n/32));
  check(!/[^0]/.test(raw.slice(128+2*n)));
  return utf.decode(Uint8Array.from(raw.slice(128,128+2*n).match(/../g),v=>parseInt(v,16)));
}
function decode(s,prefix){
  check(typeof s==="string" && s.startsWith(prefix));
  const b=s.slice(prefix.length), bin=atob(b);
  check(bin && btoa(bin)===b);
  return utf.decode(Uint8Array.from(bin,c=>c.charCodeAt(0)));
}
function image(svg,id,label){
  check(svg.startsWith("<svg ") && !/[&\\]|<!|<\?/.test(svg));
  const doc=new DOMParser().parseFromString(svg,"image/svg+xml");
  const ns="http://www.w3.org/2000/svg";
  check(doc.documentElement.tagName==="svg" && doc.documentElement.getAttribute("viewBox")==="0 0 1000 1250");
  check(doc.querySelector("title")?.textContent.startsWith("What World "+pad(id)+"/360 "));
  const tags="svg title desc defs radialGradient linearGradient stop clipPath path circle g text tspan".split(" ");
  const attrs="xmlns viewBox width height role aria-label id cx cy r offset stop-color stop-opacity x1 y1 x2 y2 d fill clip-path stroke stroke-opacity stroke-width stroke-linejoin stroke-dasharray stroke-dashoffset fill-opacity opacity transform font-family font-weight text-anchor font-size letter-spacing x y".split(" ");
  for(const node of doc.querySelectorAll("*")){
    check(node.namespaceURI===ns && tags.includes(node.tagName));
    for(const {name,value} of node.attributes){
      check(attrs.includes(name));
      if(name==="xmlns") check(value===ns);
      else check(!/[:/]|url/i.test(value) || /^url\(#[a-zA-Z0-9_-]+\)$/.test(value));
    }
  }
  const bytes=new TextEncoder().encode(svg);
  let bin="";
  for(let i=0;i<bytes.length;i+=4096) bin+=String.fromCharCode(...bytes.subarray(i,i+4096));
  const img=new Image();
  img.alt="What World · "+pad(id)+" · "+el("degree").textContent+" · "+label;
  img.onerror=()=>{if(img.isConnected)empty("Image unavailable")};
  img.src=imagePrefix+btoa(bin);
  el("frame").replaceChildren(img);
}
async function read(id,retried=false){
  request?.abort();
  const ctl=request=new AbortController(), current=()=>request===ctl;
  const d=id-1, lune=["Turtle","Hat","Spook"][Math.floor(((d+60)%360)/120)];
  piece=id;
  el("piece").value=id;
  el("prev").disabled=id===1;
  el("next").disabled=id===360;
  show("title","Piece "+pad(id));
  show("degree","Meridian "+pad(d)+"° · "+lune+" · "+(240*d)+" solar seconds");
  for(const k of ["block","facts","notice"])show(k,"");
  empty("Art unavailable");
  if(!config){show("state","Deployment not configured");return}
  const {to,url}=config;
  let height;
  show("state","Checking Sepolia…");
  const word=id.toString(16).padStart(64,"0");
  async function rpc(method,params=[]){
    for(let i=0;i<2;i++){
      check(current());
      const n=++seq;
      try{
        const r=await fetch(url,{method:"POST",credentials:"omit",redirect:"error",
          signal:AbortSignal.any([ctl.signal,AbortSignal.timeout(20000)]),
          headers:{"content-type":"application/json"},
          body:JSON.stringify({jsonrpc:"2.0",id:n,method,params})});
        check(r.ok);
        const m=await r.json();
        check(m.id===n && m.jsonrpc==="2.0");
        if(m.error?.data?.toString().toLowerCase()==="0x2f4163e7"+word)throw Error("Conflict");
        check(!m.error && digits(m.result));
        return m.result.toLowerCase();
      }catch(e){
        if(e.message==="Conflict" || !current() || i)throw e;
        await new Promise(resolve=>setTimeout(resolve,500));
      }
    }
  }
  try{
    check(BigInt(await rpc("eth_chainId"))===11155111n,"Wrong chain");
    const B=await rpc("eth_blockNumber");
    check(/^0x(?:0|[1-9a-f][0-9a-f]*)$/.test(B));
    if(!current())return;
    height=BigInt(B);
    const old=confirmed.get(to), pending=recheck.get(to);
    if(pending && height<=pending.after)throw Error(pending.reason);
    if(old && height<old.block)requireNewer(to,old.block,"Stale");
    const code=await rpc("eth_getCode",[to,B]);
    check(code.length===2+15472*2,"Edition code size mismatch");
    async function call(data,gas){
      const s=await rpc("eth_call",[{to,data:"0x"+data,gas},B]);
      check(s.length%64===2);
      return s.slice(2);
    }
    const supports=id=>call("01ffc9a7"+id.padEnd(64,"0")).then(integer);
    const identity=await Promise.all([call("06fdde03").then(str),call("95d89b41").then(str),
      call("32cb6b0c").then(integer),call("8d859f3e").then(integer),supports("80ac58cd"),supports("5b5e139f")]);
    const [name,symbol,cap,price,nft,metadata]=identity;
    check(name===title && symbol==="WWD2" && cap===360n && price===120000000000000000n &&
      nft===1n && metadata===1n,"Edition mismatch");
    const supply=integer(await call("18160ddd"));
    check(supply<=360n);
    if(!current())return;
    acceptSupply(to,height,supply);
    const minted=BigInt(id)<=supply;
    show("state",minted?"Minted":"Unminted preview");
    show("block",supply+" / 360 minted · Block "+BigInt(B));
    row("Edition",link("address/"+to,to));
    if(minted){
      row("Token",link("nft/"+to+"/"+id,"View on Etherscan"));
      const [owner,broker,sale]=await Promise.allSettled([call("6352211e"+word).then(who),
        call("50971a5b"+word).then(who),call("de74e57b"+word).then(raw=>{
          check(raw.length===128);
          const seller=who(raw.slice(0,64)), amount=integer(raw.slice(64));
          check((seller===zero)===(amount===0n) && amount%10000n===0n);
          return {seller,amount};
        })]);
      if(!current())return;
      check(![owner,broker,sale].some(v=>v.reason?.message==="Conflict"),"Conflict");
      // In this edition only list() can put a piece in contract custody.
      if(owner.value===zero || sale.value?.seller===to ||
         (owner.value && sale.value && (owner.value===to)!==(sale.value.seller!==zero)))
        throw Error("Conflict");
      const account=a=>link("address/"+a,a);
      row("Owner",owner.value && owner.value!==zero ? account(owner.value) : "unknown");
      row("Original broker",!broker.value ? "unknown" : broker.value===zero ?
        "none · 5.5% to treasury on resale" : account(broker.value));
      if(!sale.value || (!owner.value && sale.value.seller!==zero))row("Listing","unknown");
      else if(sale.value.seller===zero)row("Listing","not listed");
      else row("In escrow · Seller",account(sale.value.seller)," · "+eth(sale.value.amount));
      try{
        const uri=str(await call("c87b56dd"+word,"0x1c9c380"));
        const data=JSON.parse(decode(uri,"data:application/json;base64,"));
        check(data.name===title+" #"+id && data.attributes.some(a=>a.trait_type==="Meridian" && a.value===id));
        if(current())image(decode(data.image,imagePrefix),id,"Minted");
        return;
      }catch(e){
        if(!current())return;
        if(e.message==="Conflict")throw e;
        show("notice","Metadata unavailable · Trying the direct SVG");
      }
    }
    try{
      const svg=str(await call("44b285db"+word,"0x1000000"));
      if(!current())return;
      image(svg,id,minted?"Metadata unavailable":"Unminted preview");
      show("notice",minted?"Metadata unavailable · Showing direct SVG":"");
    }catch(e){
      if(e.message==="Conflict")throw e;
      if(current())show("notice",(minted?"Metadata unavailable · ":"")+"Image unavailable · Try Refresh");
    }
  }catch(e){
    if(!current())return;
    show("facts","");show("block","");show("notice","");
    empty("Art unavailable");
    if(e.message==="Conflict" || e.message==="Stale"){
      if(e.message==="Conflict" && height!==undefined && !recheck.has(to))
        recheck.set(to,{after:height,reason:"Conflict"});
      const label=e.message==="Stale"?"Stale response":"Inconsistent state";
      const last=confirmed.get(to);
      if(last)show("block","Last confirmed supply "+last.supply+" / 360 · Block "+last.block);
      show("state",label+" · Status unknown · Refresh at a newer block");
      if(!retried)return read(id,true);
      return;
    }
    show("state",["Wrong chain","Edition mismatch","Edition code size mismatch"].includes(e.message)?
      e.message:"State unknown · Check settings and refresh");
    el("settings").open=true;
  }
}
el("setup").onsubmit=e=>{
  e.preventDefault();
  config=null;
  const to=el("edition").value.trim().toLowerCase();
  try{
    const u=new URL(el("rpc").value.trim());
    check(address(to) && u.protocol==="https:" && !u.username && !u.password && !u.search && !u.hash);
    config={to,url:u.href};
    el("settings").open=false;
  }catch{}
  read(piece);
  if(!config)show("notice","Enter a nonzero edition address and a public HTTPS endpoint without query parameters.");
};
el("setup").oninput=()=>{config=null;read(piece)};
el("jump").onsubmit=e=>{
  e.preventDefault();
  const n=el("piece").valueAsNumber;
  if(Number.isInteger(n) && n>=1 && n<=360)read(n);
};
el("prev").onclick=()=>read(piece-1);
el("next").onclick=()=>read(piece+1);
el("reload").onclick=()=>read(piece);
read(1);
</script>
</html>
```

</details>

## Supplemental Foundry tests

The two examples below are part of this report only. They run in **separate copies** of the [WWD2 archive][archive]. For each, take the [Proof House archive][proof-archive] at `d972dc844cdd6e691151d939ff8efdf93dee08db`, SHA-256 `d5b595cf1dfe52277fcc456f4fe138c2ecca82f2ae7851bcfeb99d7483435bd1`, and copy its `src/` to `reference/src/` and `test/mocks/` to `reference/test/mocks/` under the WWD2 root. Nothing is installed or reconfigured.

### Pinned edition and upstream burner

Save the first block as `test/Supplement.t.sol`. It checks the release creation digest before deploying local fixtures. All six cases pass offline and on the block-12,410,164 fork. The ETH-only sink and missing `owner()` cases reproduce the limits of a plain release. The positive paths use the pinned ArtHouse and ImdBuybackBurner with the upstream MockPoolManager and MockIMD, the test contract acting as house curator.

| Mint | ETH sent through the burner | Mock units delivered to DEAD at 50,000 per ETH |
|---|---:|---:|
| Named broker | 0.006 | 300 |
| Self | 0.006 | 300 |
| No broker | 0.024 | 1,200 |

Each positive path first asks for one unit too many and verifies the rollback, then checks ETH settlement, token debits, disposal and burner counters. The pool check measures changes from its opening balance because a fork can hold earlier ETH. **The token and rate are synthetic: this is no evidence of real liquidity or IMD destruction.**

```sh
forge test --offline --match-path test/Supplement.t.sol -vv
forge test --offline --match-path test/Supplement.t.sol --fork-url https://sepolia.drpc.org --fork-block-number 12410164 --no-storage-caching -vv
```

<details>
<summary>Six integration and diagnostic cases for the pinned edition</summary>

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.26;

import {Test} from "forge-std/Test.sol";
import {WhatWorldEdition} from "../src/WhatWorldEdition.sol";
import {ArtHouse} from "../reference/src/ArtHouse.sol";
import {ArtStorage} from "../reference/src/ArtStorage.sol";
import {ImdBuybackBurner} from "../reference/src/ImdBuybackBurner.sol";
import {MockPoolManager} from "../reference/test/mocks/MockPoolManager.sol";
import {MockIMD} from "../reference/test/mocks/Mocks.sol";

contract Sink {
    receive() external payable {}
}

contract Supplement is Test {
    WhatWorldEdition d;
    ArtHouse h;
    ImdBuybackBurner b;
    MockPoolManager pool;
    MockIMD token;
    uint256 startETH;
    address ops = makeAddr("ops");
    address artist = makeAddr("artist");
    address infra = makeAddr("infrastructure");
    address broker = makeAddr("broker");
    address buyer = makeAddr("buyer");

    function setUp() public {
        try vm.activeFork() returns (uint256) {
            assertEq(block.chainid, 11155111);
            assertEq(block.number, 12410164);
        } catch {
            vm.chainId(11155111);
        }
        token = new MockIMD();
        h = new ArtHouse(address(this), address(new ArtStorage(address(this))), address(token));
        h.setBroker(broker, true);
        pool = new MockPoolManager(50_000);
        startETH = address(pool).balance;
        token.mint(address(pool), 1_000_000 ether);
        b = new ImdBuybackBurner(address(h), address(pool), address(token), 10_000, 200, address(0));
        h.setBuybackBurner(address(b));
        assertEq(
            sha256(type(WhatWorldEdition).creationCode),
            0x2142adcc7d07dbf3206aec523063b7214bc0ad7ce3905fbc4849200283f9120a
        );
        d = new WhatWorldEdition(ops, artist, infra, address(b));
        vm.deal(buyer, 0.12 ether);
    }

    function testLedgerAndStipend() public {
        vm.etch(broker, hex"5a5f5500");
        assertTrue(h.isEligibleBroker(broker));
        assertEq(h.balances(broker, address(0)), 0);
        assertEq(address(d.ledger()), address(d));
        assertEq(d.balances(broker), 0);
        assertEq(broker.balance, 0);
        vm.prank(buyer);
        d.mint{value: 0.12 ether}(broker);
        assertEq(h.balances(broker, address(0)), 0);
        assertEq(d.balances(broker), 0.018 ether);
        assertEq(broker.balance, 0.024 ether);
        uint256 gasObserved = uint256(vm.load(broker, bytes32(0)));
        emit log_named_uint("GAS", gasObserved);
    }

    function testSink() public {
        Sink sink = new Sink();
        d = new WhatWorldEdition(ops, artist, infra, address(sink));
        vm.prank(buyer);
        d.mint{value: 0.12 ether}(address(0));
        assertEq(d.balances(d.BUYBACK()), 0.024 ether);
        d.releaseBuyback();
        assertEq(d.balances(d.BUYBACK()), 0);
        assertEq(address(sink).balance, 0.024 ether);
        assertEq(token.balanceOf(b.DEAD()), 0);
    }

    function testWrongHouse() public {
        address predicted = vm.computeCreateAddress(address(this), vm.getNonce(address(this)) + 1);
        b = new ImdBuybackBurner(predicted, address(pool), address(token), 10_000, 200, address(0));
        d = new WhatWorldEdition(ops, artist, infra, address(b));
        assertEq(address(b.house()), address(d));
        vm.prank(buyer);
        d.mint{value: 0.12 ether}(address(0));
        d.releaseBuyback();
        vm.warp(block.timestamp + 61 days);
        (bool hasOwner,) = address(d).staticcall(abi.encodeWithSignature("owner()"));
        assertFalse(hasOwner);
        vm.expectRevert();
        b.burnEth(0.024 ether, 1, type(uint256).max);
        assertEq(address(b).balance, 0.024 ether);
        assertEq(address(pool).balance, startETH);
        assertEq(token.balanceOf(b.DEAD()), 0);
    }

    function testBrokered() public {
        settle(broker, 0.006 ether);
    }

    function testBrokerless() public {
        settle(address(0), 0.024 ether);
    }

    function testSelf() public {
        settle(buyer, 0.006 ether);
    }

    function settle(address agent, uint256 weiIn) internal {
        uint256 out = weiIn * 50_000;
        uint256 start = token.balanceOf(address(pool));
        vm.prank(buyer);
        uint256 id = d.mint{value: 0.12 ether}(agent);
        assertEq(d.ownerOf(id), buyer);
        assertEq(d.totalSupply(), 1);
        assertEq(id, 1);
        assertEq(address(d).code.length, 15_472);
        assertEq(d.artPointer().codehash, 0x20710bf3e97ee86a3f944239e413dff3610915868544750db9906d70be8d6e0e);
        assertEq(d.originalBroker(id), agent);
        assertEq(d.balances(d.BUYBACK()), weiIn);
        d.releaseBuyback();
        assertEq(d.balances(d.BUYBACK()), 0);
        assertEq(address(b).balance, weiIn);
        vm.expectRevert(abi.encodeWithSelector(ImdBuybackBurner.TooLittleOut.selector, out, out + 1));
        b.burnEth(weiIn, out + 1, block.timestamp);
        assertEq(address(b).balance, weiIn);
        assertEq(address(pool).balance, startETH);
        assertEq(token.balanceOf(address(pool)), start);
        assertEq(token.balanceOf(b.DEAD()), 0);
        assertEq(b.burnEth(weiIn, out, block.timestamp), out);
        assertEq(address(b).balance, 0);
        assertEq(address(pool).balance, startETH + weiIn);
        assertEq(token.balanceOf(address(pool)), start - out);
        assertEq(token.balanceOf(b.DEAD()), out);
        assertEq(b.totalEthSwapped(), weiIn);
        assertEq(b.totalImdBurned(), out);
    }
}
```

</details>

## ArtHouse integration example

**This experiment changes the source in a separate copy.** The upstream `recordSale` (`ArtHouse.sol` lines 455–490) splits everything it receives, so sending it 0.018 ETH at the default 15% broker rate would credit only 0.0027 ETH. The example forwards just the 0.018 ETH with ArtHouse set to credit 100% of it to an eligible broker, checks the exact increase and reverts the mint otherwise. The other five shares and all resale accounting keep their paths.

It needs an authenticated house as a fifth input and curator approval, registration and eligibility (`ArtHouse.sol` lines 198–277). The house would record 0.018 ETH as the sale amount while the edition records the full mint. The curator can change eligibility, splits and module access and so stop brokered mints, and an unapproved self-broker fails. **That conflicts with the permissionless, zero-admin requirement until the requester decides how eligibility should work.** The fixture's house is local. No Sepolia house was designated.

Six offline tests pass on seeds 0x2002 and 0x2003: approved third-party and self-brokers, absence, revoked eligibility, a changed split, and a 512-run fuzz property over 1 to 12 mints with mixed broker choices. That property accounts for every wei: ArtHouse holds nothing once brokers withdraw, the edition holds exactly its BUYBACK credit, and all recipients together receive `n × 0.12 ETH`. The variant compiles to 16,395 runtime bytes and 38,155 initcode bytes (38,315 with five argument words), inside both limits. **It is not the release.** It has no gas report, ABI export or release package, the trunk's 142 tests never ran against it, and the [published creation bytes][creation-hex] are unchanged.

<details>
<summary>Reproduce the ArtHouse path in the second copy</summary>

In `src/WhatWorldDrop.sol` replace only `ledger.credit{value: brokerLedgerShare}(broker);` inside `_payMint` with `_creditMintBroker(broker, brokerLedgerShare);`. Insert this function immediately before `_payMint`.

```solidity
    function _creditMintBroker(address broker, uint256 amount) internal virtual {
        ledger.credit{value: amount}(broker);
    }
```

Save the following as `test/HousePath.t.sol` and run `forge test --offline --match-path test/HousePath.t.sol -vv`. No mock address is a release input.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.26;

import {Test} from "forge-std/Test.sol";
import {WhatWorldEdition} from "../src/WhatWorldEdition.sol";
import {ArtHouse} from "../reference/src/ArtHouse.sol";
import {ArtStorage} from "../reference/src/ArtStorage.sol";
import {MockIMD} from "../reference/test/mocks/Mocks.sol";

contract HouseEdition is WhatWorldEdition {
    ArtHouse public immutable house;
    error InexactCredit();

    constructor(address o, address a, address i, address b, ArtHouse h) WhatWorldEdition(o, a, i, b) {
        require(address(h).code.length > 0);
        house = h;
    }

    function _creditMintBroker(address agent, uint256 amount) internal override {
        if (agent == address(house) || agent == house.BUYBACK() || !house.isEligibleBroker(agent)) {
            revert InvalidBroker(agent);
        }
        uint256 beforeCredit = house.balances(agent, address(0));
        house.recordSale{value: amount}(address(this), msg.sender, agent);
        if (house.balances(agent, address(0)) != beforeCredit + amount) revert InexactCredit();
    }
}

contract HousePath is Test {
    ArtHouse h;
    HouseEdition d;
    address agent = makeAddr("agent");
    address buyer = makeAddr("buyer");
    address artist = makeAddr("artist");

    receive() external payable {}

    function setUp() public {
        vm.chainId(11155111);
        h = new ArtHouse(address(this), address(new ArtStorage(address(this))), address(new MockIMD()));
        d = new HouseEdition(makeAddr("ops"), artist, makeAddr("infra"), address(this), h);
        h.approveArtist(artist, "Artist");
        h.setSaleModule(address(d), true);
        h.registerModuleCollection(address(d), artist);
        h.setSplit(address(d), 10_000, 0, 0, 0);
        h.setBroker(agent, true);
        h.setBroker(buyer, true);
        vm.deal(buyer, 0.12 ether);
    }

    function testNamed() public {
        checkAgent(agent);
    }

    function testSelf() public {
        checkAgent(buyer);
    }

    function checkAgent(address named) internal {
        vm.prank(buyer);
        uint256 id = d.mint{value: 0.12 ether}(named);
        assertEq(d.originalBroker(id), named);
        assertEq(named.balance, 0.024 ether);
        assertEq(h.balances(named, address(0)), 0.018 ether);
        assertEq(d.balances(named), 0);
        assertEq(d.balances(d.BUYBACK()), 0.006 ether);
        vm.prank(named);
        h.withdraw(address(0));
        assertEq(named.balance, 0.042 ether);
        assertEq(h.balances(named, address(0)), 0);
    }

    function testNone() public {
        vm.prank(buyer);
        d.mint{value: 0.12 ether}(address(0));
        assertEq(address(h).balance, 0);
        assertEq(d.balances(d.BUYBACK()), 0.024 ether);
        assertEq(d.treasury().balance, 0.024 ether);
    }

    function testIneligible() public {
        h.setBroker(agent, false);
        vm.expectRevert(abi.encodeWithSignature("InvalidBroker(address)", agent));
        vm.prank(buyer);
        d.mint{value: 0.12 ether}(agent);
        assertEq(d.totalSupply(), 0);
        assertEq(buyer.balance, 0.12 ether);
    }

    function testSplitChange() public {
        h.setSplit(address(d), 1500, 500, 7500, 500);
        vm.expectRevert(HouseEdition.InexactCredit.selector);
        vm.prank(buyer);
        d.mint{value: 0.12 ether}(agent);
        assertEq(d.totalSupply(), 0);
        assertEq(buyer.balance, 0.12 ether);
        assertEq(address(h).balance, 0);
    }

    function testFuzzEveryWei(uint256 seed, uint8 count) public {
        uint256 n = bound(count, 1, 12);
        uint256 named;
        uint256 burnerStart = address(this).balance;
        uint256 treasuryStart = d.treasury().balance;
        for (uint256 i; i < n; ++i) {
            uint256 r = uint256(keccak256(abi.encode(seed, i)));
            address minter = address(uint160(r));
            address pick = r % 3 == 0 ? address(0) : r % 3 == 1 ? address(uint160(r >> 96)) : minter;
            vm.deal(minter, 0.12 ether);
            if (pick != address(0)) h.setBroker(pick, true);
            vm.prank(minter);
            d.mint{value: 0.12 ether}(pick);
            if (pick == address(0)) continue;
            ++named;
            assertEq(h.balances(pick, address(0)), 0.018 ether);
            assertEq(d.balances(pick), 0);
            vm.prank(pick);
            h.withdraw(address(0));
            assertEq(pick.balance, 0.042 ether);
        }
        uint256 buyback = named * 0.006 ether + (n - named) * 0.024 ether;
        assertEq(address(h).balance, 0);
        assertEq(address(d).balance, buyback);
        assertEq(d.balances(d.BUYBACK()), buyback);
        d.releaseBuyback();
        uint256 paid = d.ops().balance + d.artist().balance + d.infrastructure().balance + named * 0.042 ether
            + (d.treasury().balance - treasuryStart) + (address(this).balance - burnerStart);
        assertEq(paid, n * 0.12 ether);
    }
}
```

</details>

[eip150]: https://eips.ethereum.org/EIPS/eip-150#specification
[site-archive]: https://codeload.github.com/identity-md-launches/launch-3895-build-publish-one-static/tar.gz/88eb264bccfaddb39ea8287646748d2ac8e6f258
[site-commit]: https://github.com/identity-md-launches/launch-3895-build-publish-one-static/tree/88eb264bccfaddb39ea8287646748d2ac8e6f258
[site-bundle]: https://api.imd.fun/bundles/303d9bbff30882c73c53d58aadefb655fdf34cfc64598622edad083626da9ff8
[rpc]: https://sepolia.drpc.org
[proof-archive]: https://codeload.github.com/mylesdaughtry/proof-house-contracts/tar.gz/d972dc844cdd6e691151d939ff8efdf93dee08db
[house-launch]: https://github.com/mylesdaughtry/proof-house-contracts/blob/d972dc844cdd6e691151d939ff8efdf93dee08db/launch.json
[repo]: https://github.com/identity-md-launches/goal-3891-build-test-sepolia-chainid
[trunk]: https://github.com/identity-md-launches/goal-3891-build-test-sepolia-chainid/tree/2f33ee6ba061831a865de12f9b8455b5e826e492
[archive]: https://codeload.github.com/identity-md-launches/goal-3891-build-test-sepolia-chainid/tar.gz/2f33ee6ba061831a865de12f9b8455b5e826e492
[children]: https://api.imd.fun/goals/eed287c7-dc67-4d62-831e-e9ae6eb54e7b/children
[items]: https://api.imd.fun/goals/eed287c7-dc67-4d62-831e-e9ae6eb54e7b/items
[site-result]: https://api.imd.fun/jobs/0675a9c6-a929-4080-9bf3-74dcc44b0b97/result
[house]: https://github.com/mylesdaughtry/proof-house-contracts/blob/d972dc844cdd6e691151d939ff8efdf93dee08db/src/ArtHouse.sol#L470-L491
[piece]: https://github.com/mylesdaughtry/proof-house-contracts/blob/d972dc844cdd6e691151d939ff8efdf93dee08db/src/ArtifactsPiece.sol#L304-L351
[burner-src]: https://github.com/mylesdaughtry/proof-house-contracts/blob/d972dc844cdd6e691151d939ff8efdf93dee08db/src/ImdBuybackBurner.sol#L110-L162
[art]: https://pds.ein.place/drop/what-world-002/
[plate]: https://pds.ein.place/drop/what-world-002/what-world-001.svg
[edition-src]: https://github.com/identity-md-launches/goal-3891-build-test-sepolia-chainid/blob/2f33ee6ba061831a865de12f9b8455b5e826e492/src/WhatWorldEdition.sol
[drop]: https://github.com/identity-md-launches/goal-3891-build-test-sepolia-chainid/blob/2f33ee6ba061831a865de12f9b8455b5e826e492/src/WhatWorldDrop.sol
[ledger-src]: https://github.com/identity-md-launches/goal-3891-build-test-sepolia-chainid/blob/2f33ee6ba061831a865de12f9b8455b5e826e492/src/edition/AccountedDrop.sol
[render-src]: https://github.com/identity-md-launches/goal-3891-build-test-sepolia-chainid/blob/2f33ee6ba061831a865de12f9b8455b5e826e492/src/render/PlateRenderer.sol
[tests]: https://github.com/identity-md-launches/goal-3891-build-test-sepolia-chainid/tree/2f33ee6ba061831a865de12f9b8455b5e826e492/test
[gas]: https://github.com/identity-md-launches/goal-3891-build-test-sepolia-chainid/blob/2f33ee6ba061831a865de12f9b8455b5e826e492/reports/gas.md
[package]: https://github.com/identity-md-launches/goal-3891-build-test-sepolia-chainid/tree/2f33ee6ba061831a865de12f9b8455b5e826e492/release
[verification]: https://github.com/identity-md-launches/goal-3891-build-test-sepolia-chainid/blob/2f33ee6ba061831a865de12f9b8455b5e826e492/reports/verification.md
[rehearsal-doc]: https://github.com/identity-md-launches/goal-3891-build-test-sepolia-chainid/blob/2f33ee6ba061831a865de12f9b8455b5e826e492/test/deploy/README.md
[manifest]: https://github.com/identity-md-launches/goal-3891-build-test-sepolia-chainid/blob/2f33ee6ba061831a865de12f9b8455b5e826e492/release/manifest.json
[release]: https://github.com/identity-md-launches/goal-3891-build-test-sepolia-chainid/blob/2f33ee6ba061831a865de12f9b8455b5e826e492/docs/RELEASE.md
[view-doc]: https://github.com/identity-md-launches/goal-3891-build-test-sepolia-chainid/blob/2f33ee6ba061831a865de12f9b8455b5e826e492/docs/VIEWER.md
[creation-hex]: https://github.com/identity-md-launches/goal-3891-build-test-sepolia-chainid/blob/2f33ee6ba061831a865de12f9b8455b5e826e492/release/WhatWorldEdition.creation.hex
[b01-core]: https://api.imd.fun/artifacts/7c47736b3c93c59a588d6cf27665a68509a14c85f5db5a1bd13656f735bd52ec
[b02-field]: https://api.imd.fun/artifacts/2fb5b2e40d059ba129c36a45ae2ad6bd1557538af42f286582664700bc306ed8
[b02-ledger]: https://api.imd.fun/artifacts/d65146479fe6782da6160db6171216ba919812d241dfa4d683846ae9dbb137d6
[b02-renderer]: https://api.imd.fun/artifacts/71ad0ff16ff6a4a597d370918024f365a320c6a1218b646db4a21fd4ebae64ea
[b02-mint-tests]: https://api.imd.fun/artifacts/74f97e159adc2d3545d0257c8628aeaa509ad2a77ce5581a05c27de99e615ecc
[b02-resale-tests]: https://api.imd.fun/artifacts/33b18f32d6b4e9a66711c80e293e9857b3bbe21a923911ec3e0ebb6007f927f7
[b02-edition]: https://api.imd.fun/artifacts/a021b372c62904f9d24972cc420c8bfb09467a9854622755b7cd181e281cd7d4
[b02-invariants]: https://api.imd.fun/artifacts/f4f2b7d52eebd8ccb6c0a2c08475405a652874d8b93a724c162b74b417289012
[b02-rehearsal]: https://api.imd.fun/artifacts/a0befe4758534bf148578696544cddce0dc50e7caf20cfce1e9f878d14af810f
[b02-gas]: https://api.imd.fun/artifacts/006a3eb9583a093e842eb6908901bf95b4cfccff1f5da985d7c99a7264189735
[b02-viewer]: https://api.imd.fun/artifacts/d8d2baad021a66f11d0a9b91a42b67c24bfd97c895528103d498d544bebf4f5a
[b02-verification]: https://api.imd.fun/artifacts/219061d3c4e6b54b46126aa5b79f4979b73904fd727358e922929c9c6c3eb3b1
[b03-burner]: https://api.imd.fun/artifacts/5260fe0ce08f142f54443511f2d080d1ed9bab938880e8d7c1b95ee969d9b19f
[b03-resale]: https://api.imd.fun/artifacts/79ef83713b62fae779c70c388632ffd6a86fa6732fdabcba9f82d85ee214c663
[b03-creation]: https://api.imd.fun/artifacts/a56a6ff9a15714a4f76e08b7e90f83364b06aed0336c60de22c8247fbed1f5b3
[b03-viewer]: https://api.imd.fun/artifacts/7a0447aaae959c32827d4c292ac83401b99797db8f413aa6a80bbd5853100248
[b04-resale-grid]: https://api.imd.fun/artifacts/c47f7a609911d8f72e99573dfb3de55dc417a3aa7d0a3f391b292253642d89d9
[b04-creation-helper]: https://api.imd.fun/artifacts/4661214ceb385a6c3c42a34f38a7370033bb08d87f2dc67780219d3fd017f785
[b04-field-format]: https://api.imd.fun/artifacts/846b73fa8c2fb8e0cde1397fe47c66c758fa3af7d0591424deabb572068fbd30
[b04-metadata-fallback]: https://api.imd.fun/artifacts/16ea11809d1d8b80944284aa25d71c7ab5936a0947a2e9a04766b09a67ba30fd
[b04-release-handoff]: https://api.imd.fun/artifacts/3fc3eeef3a0e37f10ed02ce29ed40f413f086c742b01e71482fdd24fae23b219
[b04-gas-refresh]: https://api.imd.fun/artifacts/4a09ee35bb23fb94cba70b6de49db2e3d03193f1e62bec92b000067a8a75ed12
[b04-final-verification]: https://api.imd.fun/artifacts/9bf6474d32373f63e3f89b00b247cd06bb8abe8c2a866c77a2a086cb9ecdd016
