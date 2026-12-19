# D.S.I art taste reference: reading one consenting wallet's art collecting, then writing a new piece in code

Ethereum mainnet, 2017 to 19 December 2026 (the last observed day; the rest of December is unobserved). Use only with the holder's consent. Every example is a public collection, public artwork, public credit record or institutional/DAO wallet. No private person's wallet is analysed or named.

This is the second D.S.I reference. It builds on two earlier ones and cites them:

- the [D.S.I collector reference][C] (18 Dec 2026): category tree, trait schema, contract registry, keyless recipe;
- the [D.S.I PFP reference][P] (19 Dec 2026): the chosen-against-chance method and the copy boundary;
- the [free data sources report][F] (pinned revision b26305d): provider limits seen on 4–5 Dec 2026.

It closes the collector reference's open gaps: visual metrics tested on only two stills, creator attribution untested for Manifold / Transient Labs / shared contracts, and no calibrated holding figures for art. **Some of those gaps stay open; section 16 says which.**

## How to read this report

- Every number comes from one of four merged result files (called here "ledger and media results", "attribution and visual-language results", "long-form, movement, holding and technique results", and "brief, AI, critique and rights results"). Each was written from investigators' own requests and measurements. The merge step checked file hashes, arithmetic and several chain reads again, but **did not rerun the network tests, log scans, holder histories or renders**. Where this report says "measured" it means measured by those investigators on 19 Dec 2026 unless another date is given.
- **Source warnings that stay open.** Several results flagged source rechecks that failed without naming the page: one failed on the media route, seven on creator attribution, four on the visual-words literature, one on holding figures and two on critique sources. Statements resting on those pages are marked "provisional". Nothing in this report fills such a gap with a guess.
- The Nifty Gateway closure date (23 Apr 2026) and third-party format descriptions came from a page that failed recheck; treat them as unconfirmed.
- Provider behaviour (rate limits, archive access) is what was observed on the day. It is not a promise.
- Addresses: every contract address below was read with `eth_getCode` at a named block and returned runtime code (checked by the investigators and, for several, repeated by the merge). Code at an address proves a contract exists there. It does not prove who made it, which version ran earlier, or what it was used for.

---

## 1. Reading a whole history and telling chosen from received, without paid keys

### 1.1 Rules before any lookup

Agree account, dates, purpose, which providers will see the queries (even topic queries disclose a wallet), retention and deletion **before** lookup. Use a local node or index if disclosure to providers is not acceptable. Never expand to "related" accounts. One record per decision; a separate record per work; a separate quantity history. Keep received and unknown items in the custody history but out of any claim about preference.

### 1.2 Two public test wallets and what they showed

The route was tested on two public institutional wallets, not private ones:

- Nouns DAO executor (called N here): [0x0bc3807ec262cb779b38d65b38158acc3bfede10](https://etherscan.io/address/0x0bc3807ec262cb779b38d65b38158acc3bfede10#code), 4,721 bytes of code at block 26,660,000, SHA-256 prefix 6ce2eca9cab0b91f. Source: [Nouns directory][lN].
- ENS DAO wallet (called E here), excluding its endowment: [0xfe89cc7abb2c4183683ab71653c4cdc9b02d44b7](https://etherscan.io/address/0xfe89cc7abb2c4183683ab71653c4cdc9b02d44b7#code), 11,395 bytes, prefix b9c3057c672da4a3. Source: [ENS DAO proposal][lE].

Fixed cutoff: block 26,660,000 (0x196cca0), [block page](https://etherscan.io/block/26660000), 18 Dec 2026 21:43:35 UTC, hash `0x7d189de5ea28c8ef4e5453c8c8d004615e6e4595838914c5b3891a81834e9040`, corroborated by PublicNode and Tenderly. Start of 2017 was bounded at block 2,912,406 (2016-12-31 23:59:31 UTC) / 2,912,407 (2017-01-01 00:00:03 UTC) by Tenderly timestamp search; block 2,900,000 is 2016-12-29 22:38:10 UTC. Pocket and Tenderly reported finalized block 0x196daf0. Recheck the block hash after paging and rescan if the chain reorganised.

A free index (Routescan) listed **8,495** candidate rows for N and **20,566** for E. **Neither wallet's normal transaction list contained any of its NFT transaction hashes**, so a plain transaction list is useless for finding NFT activity; transfers have to be discovered from event logs or the token-transfer actions.

Code reads (Pocket `eth_getCode` at the given blocks; presence cannot prove control or earlier implementation):

| Contract | Blocks | Bytes · SHA-256 first 16 hex |
|---|---|---|
| Nouns executor, [0x0bc3…fe10](https://etherscan.io/address/0x0bc3807ec262cb779b38d65b38158acc3bfede10#code) | 26,660,000 | 4,721 · 6ce2eca9cab0b91f |
| ENS DAO wallet, [0xfe89…b7](https://etherscan.io/address/0xfe89cc7abb2c4183683ab71653c4cdc9b02d44b7#code) | 26,660,000 | 11,395 · b9c3057c672da4a3 |
| [Nouns DAO proxy 0x6f3e…9d](https://etherscan.io/address/0x6f3e6272a167e8accb32072d08e0957f9c79223d#code) | 17,226,794 and 26,660,000 | 1,072 · 6c1fc236e8f7e222 |
| [Mint emitter 0x9d90…59ef](https://etherscan.io/address/0x9d90669665607f08005cae4a7098143f554c59ef#code) | 17,226,794 and 26,660,000 | 843 · c824c5f95450e242 |
| [Single-token emitter 0x40f1…98104](https://etherscan.io/address/0x40f1e7025683e7b0fb6de4dc85b933681bc98104#code) | 18,754,871 and 26,660,000 | 271 · 31069e85a155683c |
| [Name transfer emitter 0x57f1…47ea85](https://etherscan.io/address/0x57f1887a8bf19b14fc0df6fd9b2acc9af147ea85#code) | 15,627,397 and 26,660,000 | 10,542 · a3f26fbb794f9c34 |
| [Seaport-style order emitter 0x0000…e581](https://etherscan.io/address/0x00000000006c3852cbef3e08e8df289169ede581#code) | 15,627,397 and 26,660,000 | 24,446 · b576eb61c2dfd354 |

### 1.3 Route A: the free index (Routescan), with its measured limits

Request shape (GET, no key, lowercase wallet address W):

```
https://api.routescan.io/v2/network/mainnet/evm/1/etherscan/api
  ?module=account&action=A&address=W&startblock=L&endblock=U&page=1&offset=10000&sort=asc
A = tokennfttx | token1155tx | txlist     L = 0, U = 26660000
```

Measured limits:

- **Hard ceiling of page × offset = 10,000.** Asking for page 2 of the ENS wallet's 1155 list returned HTTP 200 with status 0 and a null result ([the request](https://api.routescan.io/v2/network/mainnet/evm/1/etherscan/api?module=account&action=token1155tx&address=0xfe89cc7abb2c4183683ab71653c4cdc9b02d44b7&startblock=0&endblock=26660000&page=2&offset=10000&sort=asc)). A single page alone missed **10,561** rows for that wallet.
- Rate status ([endpoint](https://api.routescan.io/v2/rate-limit-status)): 2 requests per second, 10,000 per period; reset unknown. The investigators serialised requests and spaced successes by 0.6 s.
- The message says "OK" even for empty arrays, so check status, type, order and block bounds yourself.

**Verified shortcut for pages that fill up.** When a page returns 10,000 rows, keep only rows from blocks strictly before the last block b, then restart at page 1 with start block b inclusive. If b equals the start block, reconcile that block through receipts before moving on. Keep a short, successful page whole. Three GETs on the ENS wallet matched the recursive method's full multiset:

| Start block · end fixed at 26,660,000 | Returned | Last block | Kept | Request + parse (s) |
|---|---:|---:|---:|---:|
| 0 | 10,000 | 18,754,871 | 9,036 | 0.236 |
| 18,754,871 | 10,000 | 19,579,628 | 9,512 | 2.866 |
| 19,579,628 | 2,013 | 23,336,091 | 2,013 | 1.753 |

**Cross-check by splitting.** Discard any full parent range and split inclusive ranges at floor((L+U)/2), the right half starting at the next block; fall back to a single block or record a hole. The matching export took 45 successful GETs (22 full internal nodes, 23 leaves, 14 empty), about 53.63 s summed request and parse plus spacing. A 15,025-row spike sits in blocks 18,754,850–18,754,874 (5,025 + 4,000 + 6,000 rows over three sub-ranges). Other non-empty leaves: 13330001–16662500 (8 rows), 18328751–18745313 (3), 18849455–18953594 (3), 18953595–19161875 (2), 19161876–19995000 (5,510), 19995001–26660000 (10).

Other actions are one GET each. Normal transactions: 42 for N, 119 for E. Page normal and currency histories separately to catch advances and refunds, and join them to the NFT hashes including internal calls.

### 1.4 Route B: a second index (Blockscout)

`GET https://eth.blockscout.com/api/v2/addresses/{W}/token-transfers?type=ERC-721%2CERC-1155` ([docs][lB]). Lowercase addresses gave HTTP 500; the directory-cased N address also gave 500. The ENS wallet returned 50 rows, then 50, then HTTP 500 (7.69, 7.62 and 5.58 s). Follow the whole `next_page_params` object and keep the `type` parameter. Cursors seen were (index, block_number) = (2756, 19579628) then (2706, 19579628). Header `x-ratelimit-limit` 180, remaining 178→177→176; reset and cause unknown. Failed or repeated cursors mean the traversal is incomplete. Treat any surviving pages as a non-random subset.

### 1.5 Route C: raw event logs by topic, no art-contract list

Method: POST `eth_getLogs` with `{"fromBlock":hex(L),"toBlock":hex(U),"topics":filter}` to [MEV Blocker][lM] (a keyless endpoint that accepts it). No emitter filter. For a wallet W, left-padded to 32 bytes, use three filters per wallet, one wallet per private query:

```
T = Transfer(address,address,uint256)
S = TransferSingle(address,address,address,uint256,uint256)
B = TransferBatch(address,address,address,uint256[],uint256[])
C = ConsecutiveTransfer(uint256,uint256,address,address)
filters = [T,W]  |  [[T,S,B,C],null,W]  |  [[S,B,C],null,null,W]
```

Compute topics with Ethereum Keccak-256 (`cast keccak 'Transfer(address,address,uint256)'`). Layout rules: an [ERC-721][l721] Transfer (24 Jan 2018) has four topics and empty data (from/to are topics 1/2); the three-topic [ERC-20][l20] Transfer (19 Nov 2015) is a payment, not an NFT; [ERC-1155][l1155] (17 Jun 2018) single/batch events put the account in topics 2/3 after the operator and can carry fungibles; [ERC-2309][l2309] (8 Oct 2019) ConsecutiveTransfer puts the account in topics 2/3 and the last ID in data. Expand intervals inclusively once and check double emission.

Scan in inclusive 10,000-block windows, from 12,900,000 up to the cutoff, then 2,900,000 to 12,899,999, shortening the ends. **Provider limits measured here:** MEV Blocker returned error −32602 for a 50,000-block window (limit 10,000), −32005 for a window with more than 10,000 hits (18,750,000–18,759,999) and exactly 10,000 hits without error for 18,754,864–18,754,882 (so also split). The run used 308 HTTP 200 batches (297 × 24 calls, one × 3, ten × 2), 7,151 calls, nine limit errors and one full response; 7,141 final intervals tiled with no gaps or overlaps (2,377 / 2,387 / 2,377 across the three filters); it resumed after 25 timeouts; batch spacing 1.25 s then 1.6 s, and no HTTP 429 was logged. Other providers behaved differently for the same third filter: PublicNode demanded a personal archive token, Pocket allowed 1,000 blocks and Tenderly 1,500; PublicNode also rejected historical code reads. **A failed request is "unknown", never zero.** Pin a cutoff, recheck capabilities, publish coverage by interval.

Union logs by chain/blockHash/txHash/logIndex (a self-transfer appears twice), sort by block, transaction index, log index, batch index; validate direction, padding and layout; decode Single as two uint256 words and Batch by zipping equal arrays and keeping repeats.

**Raw logs against the index (public wallets, 100% agreement in these two cases):**

| Wallet · event | Routescan | Raw | Matched | Only index / only raw | In / out / self | Distinct tx |
|---|---:|---:|---:|---:|---:|---:|
| Nouns executor · 721 | 8,464 | 8,464 | 8,464 | 0 / 0 | 7,475 / 989 / 0 | 1,838 |
| Nouns executor · 1155 | 31 | 31 | 31 | 0 / 0 | 28 / 3 / 0 | 31 |
| ENS DAO · 721 | 5 | 5 | 5 | 0 / 0 | 4 / 1 / 0 | 5 |
| ENS DAO · 1155 | 20,561 | 20,561 | 20,561 | 0 / 0 | 61 / 20,499 / 1 | 58 |

Coverage = matches ÷ raw = 100% in each row. All matched 1155 events were Singles; no Batch or ConsecutiveTransfer was seen. The Nouns wallet spans 1,869 transactions and the ENS wallet 63. Of 29,774 distinct logs, 713 were three-topic Transfers with one data word (ERC-20-shaped, excluded), leaving **29,061** NFT logs: 8,469 four-topic Transfers and 20,592 Singles; first and last candidate blocks 12,985,732 and 26,592,223. Comparison hashes (SHA-256 of the sorted, pipe-joined tuples, UTF-8, LF, no header): Nouns 721 `18c04ffe5d1294ffadfb57a009c27b20ea383277d55dd3e40643a39457853c59`; Nouns 1155 `cf59f09ef5815314f1821b73f962439f9db512ad621b544f917f5a5893b54d48`; ENS 721 `4181a4b0dec9da35df6d2f5fb11dd5ebc94180693829e5cf4f9884981f03ac1c`; ENS 1155 `18093b8accd5dab2700c904b8628998574233b35c269e213905db2d9150774d3`. Routescan lacked a log index, so tuples were compared as (block, blockHash, txHash, contract, from, to, tokenID, quantity).

### 1.6 Who acted and who paid (receipts and traces)

For each hash use `eth_getTransactionByHash`, `eth_getTransactionReceipt` and [`trace_transaction`][ltr] on Pocket. Exclude reverted branches; net actual debits and refunds per currency and action; avoid double counting value through delegate calls; keep native, wrapped, ERC-20, gas and escrow apart.

For the ENS wallet's 63 hashes: 63 transactions and 63 traces (139 entries), batches up to 10; the wallet was never the outer sender. Only [one transaction](https://etherscan.io/tx/0xa30c3c3a8143e6a7a4d37ef77712c801c4e517533c1cf722919f5a85e2e6ca36) had the wallet in any trace from/to (six entries), with zero native value from it. In 26 transactions with 20,499 outward Singles the wallet was never the operator. Pocket returned HTTP 429 on the last three after six ten-call batches one second apart and four null receipts in the first ten; backoff, smaller batches and Tenderly receipts (eight at a time) recovered all 63 receipts, matching all 20,566 keys, emitters, topics and data. The first 100 Blockscout rows matched 100 raw (txHash, logIndex) pairs.

### 1.7 Four worked cases that decide "chosen" versus "received"

1. **Executor-directed bulk mint.** [Tx at block 17,226,794](https://etherscan.io/tx/0x08bcd17d6703250b922813b54c27092338246db3b9daf4bae32b7ed2ecf012d2): success, outer sender not the DAO wallet, value 0, input selector `0xfe0d94c1` (`execute(uint256)`, argument 278). The receipt has 5,007 logs, 5,000 of them four-topic Transfers from zero to the DAO wallet for distinct IDs 103409–108408 at the mint emitter. Of 11 trace entries, the path [0,2] enters the DAO wallet through `0x0825f38f` (`executeTransaction(address,uint256,string,bytes,uint256)`); its child [0,2,0] sends 3,885,000,000,000,000,000 wei (3.885 ETH) to the emitter with `0xefef39a1` and one word 5000; a sibling branch [0,1,0] sends 55 ETH elsewhere. Record the 3.885 ETH call separately and **never price the mint at the whole transaction's outflow**. This is one bulk action with no demonstrated selection of any individual design.
2. **Paid elsewhere, delivered here.** [Tx at block 15,627,397](https://etherscan.io/tx/0x8734ca8a4570684f68c2b93cd6d232fad41e5acb9420b3db885d85bacebb3b54): success, two logs; the [OrderFulfilled][lS] event (`OrderFulfilled(bytes32,address,address,address,(uint8,address,uint256,uint256)[],(uint8,address,uint256,uint256,address)[])`) names the ENS wallet as recipient of one type-2 NFT; two type-0 native legs of 1,004,250,000,000,000 and 25,750,000,000,000 wei sum to the transaction value 1,030,000,000,000,000 wei (see [item types][lI]). The sender is not the wallet and none of six trace entries touches it. Record "paid delivery with outside funding"; gift, reimbursement and the wallet's own selection are unresolved.
3. **An apparent disposal that is not one.** [Tx at block 18,754,871](https://etherscan.io/tx/0x169d303da05b6f53ea435402ccd68676b58c89b7b914fb06d5fd8ed176a2fd3c): outer sender not the wallet, value 0, success, 1,000 TransferSingle logs naming the wallet as "from", none naming it as operator, neither of two trace entries touching it. Prior approval cannot be excluded by logs alone, and the balance check below contradicts the event history.
4. **Mint logs without custody.** [Nouns token 0x9c8f…c03](https://etherscan.io/address/0x9c8ff314c9bc7f6e59a9d9225fb22946427edc03#code): 17,520 bytes at block 12,985,732 and at the cutoff block, prefix 027b13f031d51c51. Grouping the wallet's 1,654 raw token rows by (hash, ID) gives **825 pairs** that go zero → wallet → other in the same transaction. The token source [passes owner() as creator][lnounsToken] and the [base mint][lbase721] assigns ownership directly to the destination while emitting both transfers. In the [first such transaction](https://etherscan.io/tx/0xda9119e2e7b10039d44525dd441681610ae9939e80845913429434e3722db465) (receipt status 1, log indexes 256/257 for ID 0 and 260/261 for ID 1, no trace call from/to the wallet in 17 entries), at block 12,985,732 `owner()` = the wallet, `ownerOf(0)` and `ownerOf(1)` were nonzero and different from the wallet, and `balanceOf(wallet)` = 0. **Do not score such pairs as purchases, sales or instant resales.**

**State check for 1155 quantities.** Fold every observed quantity in block order (+in, −out, self nets zero) and compare with `balanceOf` (selector `0x00fdd58e` + padded address + padded ID) at Tenderly:

| Emitter · token ID | Flows including self | Chain result |
|---|---|---|
| [Single-token emitter](https://etherscan.io/address/0x40f1e7025683e7b0fb6de4dc85b933681bc98104#code) · ID 1 | 5,001 in, 15,000 out (one self on each side) | At block 18,754,852 code and call empty; at 18,754,853, 18,754,874 and the cutoff the balance was 1, code 271 bytes. The events imply −9,999 from deployment to burst end. **Quarantine this history.** A perfect transfer match cannot validate those disposals. |
| [Second emitter 0xa90b…5844b](https://etherscan.io/address/0xa90b94f8f8828634a279ee95abe243a45795844b#code) · ID 0 | 20,000 in, 5,500 out | Balance 0 at 19,572,506, 20,000 at 19,572,507, 14,500 at 19,579,628 and at the cutoff; code 270 bytes, prefix 612864ce824fd82b throughout. State reconciles; no inference of sale or taste. |

### 1.8 Classification rules

Record per event: key, sources, decision id/time, origin, mechanism, payer, beneficiary, authority, currencies, visibility, scope, uncertainty, exclusions. Use [Seaport order models][lO] and the choice scope in [P].

| Label | Minimum positive evidence |
|---|---|
| Own mint | Issuance plus a verified wallet mint/claim action (including decoded smart-account execution) linked to delivery. A free claim can qualify. Zero origin alone may be an airdrop; a lazy mint can also settle a sale. |
| Listing purchase | Buyer-authorised take matched to the delivered NFT, order side, recipients and settlement debits; reconcile fees, seller proceeds, refunds. Keep a bundle price at bundle level unless allocated. |
| Accepted buyer offer | Recover the executed buyer order or authenticated bid and its scope; match bidder-funded offer items to payouts and the NFT to its beneficiary; on Seaport join order hash, offerer, offer and consideration with actual transfers. Seller submission and zero native value are clues only. A seller accepting funds is disposing, not buying. |
| Received / unresolved | Delivery without demonstrated choice. Do not relabel "no payment" as gift or spam. Hold wrappers, migrations, lending, staking, escrow, self-moves and anomalies apart from purchases and sales. |
| Visual eligibility | At the last decision (including the bid date), credit only revealed picks; recover criteria predicate, root and proof, credit the constraint alone. Seller picks, blind mints, open quantities and collection bids give no individual visual vote. Separate primary and resale. Keep sold picks; collapse edition copies and repeated fills per decision. |

**Not covered:** no confirmed DAO bid in these cases; no live Batch/range event validation; constructor-assigned tokens can lack 721 logs (the 2017 CryptoPunks registry needs its own adapter); no calibration of individual intent, marketplace share, holding time or art resale; no benchmark of 10,000 distinct receipts. Whole-wallet recall on a private wallet has not been measured.

### 1.9 Routing summary

1. Pin the chain, cutoff block and finalized block; find the 2017 start by timestamp.
2. Discover transfers both directions by raw topics without a contract list; split failed or capped spans into disjoint inclusive tiles; deduplicate and order by block/tx/log/batch.
3. Use indexes only as cross-checks; keep raw pages, cursors, statuses and times.
4. Join receipts, transaction input/value, settlement events and payment legs; keep gross cost, seller proceeds, fees, royalties, refunds and gas apart per currency; collapse crossed orders.
5. Reconcile ownership/balance at the cutoff; quarantine anything that does not reconcile.

---

## 2. Fetching and rendering the works

### 2.1 Pinning and resolving media

Pin first. PublicNode: `eth_chainId` → 0x1; `eth_blockNumber` → 0x196db01 (26,663,681); the [block](https://etherscan.io/block/26663681) hash `0xbd1f72585cf3189533608098ea6d2e97b33b58f968ea1cc7f82730fb18b1fe24`, timestamp 1797674531 (10:02:11 UTC, 19 Dec 2026). Calls: `eth_call` with `[{"to":C,"data":selector+hex64(i)},B]`; ERC-721 `tokenURI` is `0xc87b56dd`, ERC-1155 `uri` is `0x0e89341c`, `tokenByIndex` `0x4f6ccce7`. [JSON-RPC format][lrpc].

Results of the fixed sample (nine contracts × six tokens, **a convenience sample that weights contracts equally, repeats assets and favours early IDs; it does not estimate survival**): after recovery **54/54 token JSON objects and media for 53/54 (98.1%)**, versus **41/54 JSON (75.9%) and 34/54 media (63.0%)** on the first pass. Counting only tokens with every targeted image and declared animation recovered, 28/54 on the first pass and 53/54 finally (HTML documents counted without testing their runtime dependencies). Images by ID: 24 JPEG, 14 PNG, six SVG, five MP4, four GIF; the 20 animation URLs gave 12 HTML and eight MP4.

Contracts probed (runtime code length · SHA-256 first 16 hex at block 26,663,681):

| Collection (registry name) | Address | Code bytes · digest | JSON first/final | Media first/final | Route observed |
|---|---|---|---|---|---|
| Art Blocks V0 | [0x059edd72cd353df5106d2b9cc5ab83a52287ac3a](https://etherscan.io/address/0x059edd72cd353df5106d2b9cc5ab83a52287ac3a#code) | 24342 · b42bf52f57345634 | 6/6 | 6/6 | PNG plus generator HTML |
| Async Art | [0xb6dae651468e9593e4581705a09c10a76ac1e0c8](https://etherscan.io/address/0xb6dae651468e9593e4581705a09c10a76ac1e0c8#code) | 2240 · e61e7ec0556d03e0 | 6/6 | 6/6 | Bare CIDs, JPEG |
| Curio Cards wrapper | [0x73da73ef3a6982109c4d5bdb0db9dd3e3783f313](https://etherscan.io/address/0x73da73ef3a6982109c4d5bdb0db9dd3e3783f313#code) | 14904 · 7c7d9d0857604cd8 | 6/6 | 6/6 | ERC-1155, JPEG |
| Foundation | [0x3b3ee1931dc30c1957379fac9aba94d1c48a5405](https://etherscan.io/address/0x3b3ee1931dc30c1957379fac9aba94d1c48a5405#code) | 2261 · b5fa17d256c693e8 | 5/0 | 6/6 | directory metadata.json; five MP4, one JPEG |
| KnownOrigin | [0xabb3738f04dc2ec20f4ae4462c3d069d02ae045b](https://etherscan.io/address/0xabb3738f04dc2ec20f4ae4462c3d069d02ae045b#code) | 24567 · ad6cbb3abf8d43f6 | 0/0 | 6/6 | IPFS; two GIF + MP4 pairs |
| MakersPlace (MakersTokenV2) | [0x2a46f2ffd99e19a89476e2f62270e0a35bbf0756](https://etherscan.io/address/0x2a46f2ffd99e19a89476e2f62270e0a35bbf0756#code) | 16701 · cc58f94e3d81b155 | 0/0 | 6/6 | double prefix, camel-case preview field |
| Nifty Gateway Neon Future | [0xe234fe15674d7e98313b2ed2c7bcf723540ab43c](https://etherscan.io/address/0xe234fe15674d7e98313b2ed2c7bcf723540ab43c#code) | 9509 · 1bbcfc4f5daa3dcf | 6/6 | 6/6 | two PNG + MP4 pairs across six IDs |
| SuperRare V2 | [0xb932a70a57673d89f4acffbe830e8ed7f75fb9e0](https://etherscan.io/address/0xb932a70a57673d89f4acffbe830e8ed7f75fb9e0#code) | 6611 · c379aacb513b3671 | 6/4 | 6/5 | Pixura gateway, one timeout, large GIF |
| Terraforms | [0x4e1f41613c9084fdb9e34e11fae9412427480e56](https://etherscan.io/address/0x4e1f41613c9084fdb9e34e11fae9412427480e56#code) | 22069 · 14f69ddff34a2575 | 6/6 | 6/6 | inline SVG plus hosted HTML |

Registry names (including the provisional MakersPlace one) imply no authorship. Token probes: AS, FN, MP, NG and SR used `tokenByIndex` 0–5 (decimal IDs returned, e.g. SuperRare 4435–4440, Async 348–351, 355, 356, Nifty Gateway 45200020001–3 and 45200030001–3); Art Blocks 0–5; Terraforms and Curio 1–6; KnownOrigin 3,000,000–3,005,000 by 1,000. ID 1 reverted on SuperRare, Nifty Gateway and KnownOrigin, so never assume IDs start at 1. All 54 `tokenURI`/`uri` returned non-empty strings. Curio's `totalSupply(uint256)` reverted on dRPC for each ID; `exists(uint256)` (0x4f558e79) returned 1 for IDs 1–6 ([ABI][m14]).

### 2.2 Decoding pointers

- [Data URIs][m8]: split at the first comma, keep the type, percent-decode, then decode base64 recursively.
- IPFS: `https://ipfs.io/ipfs/CID/path` ([gateway][m7], [best practice][m6]); strip one redundant `ipfs/`; accept bare CIDs only with evidence; keep the gateway literal. Verify and pin the DAG locally for integrity.
- `ar://ID/path` → `https://arweave.net/ID/path` (redirects followed). An Arweave control fetch (HTTP 200, 12,517 bytes, an explorer page) is excluded from all token rates.
- ERC-1155 `{id}` is replaced by 64 zero-padded lowercase hex digits without 0x. 721 metadata is optional and mutable; 4906 `MetadataUpdate` events ([EIP-4906][m5], 2022-03-13) are refresh hints only.
- Check [media fields][m10] independently (image, animation, preview). Use credential-free fetches, revalidate redirects, bound decoded size and time, back off per Retry-After, reject error bodies.

### 2.3 Transport experiment (what failed and what recovered)

Python requests, six workers, 10 s timeout, 32 MiB cap per body; literal HTTPS first, then ipfs.io → gateway.pinata.cloud → dweb.link.

| Pass | What happened | JSON | Media |
|---|---|---:|---:|
| First | Art Blocks, Nifty Gateway, SuperRare metadata direct 200; Terraforms inline. Async, Curio, Foundation 1–5 got 429 then 200. Foundation 6, KnownOrigin and MakersPlace metadata got 429 on all three gateways. | 41/54 | 34/54 |
| Larger download | Retry once, three workers, 35 s, 128 MiB; w3s.link returned 429 on 13 metadata and five Foundation media. SuperRare 4439 and both Nifty Gateway videos recovered. | 41/54 | 35/54 |
| Additional gateway | `https://ipfs.pixura.io/ipfs/` for the Foundation, KnownOrigin and MakersPlace gaps: 200 for 13 metadata, 12 image, two animation. | 54/54 | 47/54 |
| Schema repair | MakersPlace `imageUrl` (equal to `properties.preview_media_file.description`) fetched from the literal MakersPlace gateway: six 200 JPEGs. | 54/54 | 53/54 |

SuperRare 4437 timed out at Pixura ([URL](https://ipfs.pixura.io/ipfs/QmfQYsL8KpRSgx9i68Z4Fh14Lt2ZAmWuJPRWgv8qvebSCc)) even with more time (persistence unknown); 4439 returned a 41,167,417-byte GIF. Nifty Gateway's six video responses were cut off by the first cap. Nifty Gateway videos lived under `media.niftygateway.com/video/upload/…` (two source videos of 101,142,470 and 102,215,092 bytes, shared by three IDs each).

Token-level reconstructions: Art Blocks metadata `https://api.artblocks.io/token/i` redirects to `https://token.artblocks.io/1/C/i`; image `https://media-proxy.artblocks.io/1/C/i.png` (redirects to S3), animation `https://generator.artblocks.io/1/C/i`; the generator HTML names an external [p5.js 1.0.0](https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.0.0/p5.min.js) script and embeds `tokenData`. Async JSON tokenType marks IDs 348 and 355 as "master" and the rest "layer" (metadata labels only). Terraforms: image is a base64 inline SVG, animation is `https://tokens.mathcastles.xyz/terraforms/token-html/i` (a hosted path distinct from the contract's own HTML getter).

SHA-256 prefixes (12 hex) of decoded pieces for each of the 54 tokens were recorded (e.g. Art Blocks 0: JSON `5a941edb47e7`, PNG 310,872 bytes `d25950575867`, HTML 6,121 bytes `bb25f6ac966b`; Terraforms 1: JSON `5a53eca31fbc`, SVG 32,840 bytes `bb6df8067181`, HTML 60,950 bytes `ab2b50197278`; SuperRare 4438 GIF 20,586,087 bytes `f8d94e7ef680`). The full list lives in the ledger and media results; the examples show what to store: format, byte count and hash for JSON, image and animation separately.

### 2.4 What changes between records

- PublicNode refused historical `eth_call` at block 20,000,000 and at 26,663,581 for Terraforms 1, Art Blocks 0 and Foundation 1 (HTTP 403 / −32602), echoing the free-data report's warning; dRPC served the older calls, and for Art Blocks 0 and Foundation 1 returned the same pointer strings as now (which says nothing about what servers delivered then).
- Terraforms #1's raw URI changed from SHA-256 prefix 6ab0fdf3009c51b3 to 23987cc3f813a8d9; only the `image` field differed; the decoded SVG went from 32,838 bytes (90d7332b0669) to 32,840 (bb6df8067181). A byte change was established, not its cause or visual significance.
- Art Blocks V0 project 0 is locked for script edits (source [match][m13]: `projectScriptInfo(0)` gave head words 192, 1, 1, 416, 1, 1, fifth word locked = true), but `updateProjectBaseURI` has no unlocked guard and `tokenURI` has a base-URI branch: classify scripts as constrained and hosted metadata as unproven frozen.

---

## 3. Rendering generative code and animation

### 3.1 Running the code on chain

At block 0x196db00 (hash `0x092f3cf1b743b43eb08311cfe28dbf36eaae1e790831b560b280d2e9b5dd5df9`, 10:01:59 UTC) the following code lengths (Keccak-256) were read: Art Blocks V0 24,342 (`0x4d896843…bf3a9`), Terraforms 22,069 (`0x2a5310da…1fa7`), Nouns token 17,520 (`0xd4e5a9df…9f11`) and the Art Blocks generator-HTML contract [0x953D288708bB771F969FCfD9BA0819eF506Ac718](https://etherscan.io/address/0x953D288708bB771F969FCfD9BA0819eF506Ac718#code) 2,227 bytes (`0x4d9be648…d83e`).

Calls and answers (eth_call, pinned block 0x196db00):

| Call | Selector | Answer |
|---|---|---|
| Art Blocks showTokenHashes(0) | 0x271aaab4 | one hash `0x722899b10c66da3b72fb60a8e71df442ee1c004547ba2227d76bed357469b4ea` |
| projectScriptInfo(0) | 0x4aa6d417 | p5js 1.0.0, one script, locked true, paused true, "curated", interactive ("click to animate, space bar changes background colour") |
| projectScriptByIndex(0,0) | 0x8c3c9cdd | 5,519 bytes, SHA-256 `d6e475f3…0390` |
| generator getTokenHtml(core,0) | 0x17a85465 | 230,431 bytes, `5f92ee0c…4463d` |
| Nouns dataURI(1) | 0x5ac1e3bb | 14,069 bytes |
| Terraforms tokenSVG(1) / tokenHTML(1) / tokenHTML(2) | 0x9bac5f7a / 0xb79bebaf | 32,826 / 60,950 / 59,341 bytes |

The generator payload (gzip, base64) decodes to 623,013 bytes, SHA-256 `3e0d5d8be7c1179dd16e1f68651fc5783d71b05cd32c2f7ade571a7350f489ab`, identical to the cdnjs p5 1.0.0 file (which carries a misleading "v0.10.2" banner; cdnjs 0.10.2 is a different file, `f08030b5…b8c7`). Trust checked bytes, not banners. The same payload can be recovered through the Art Blocks on-chain file store (`getDependencyDetailsV2` with `p5@1.0.0` as right-padded bytes32; [docs][rab]), untested.

The two records for one token can differ: Terraforms #1 returned a hosted HTML (60,950 bytes, digest `ab2b50197278`) at the media block and a different digest from the contract at the next block; Art Blocks #0's hosted page (6,121 bytes, external p5) and the generator contract's page (230,431 bytes, embedded library) are different packages. Compare seed, script and dependencies before equating two views.

### 3.2 Render protocol

Archive dependencies with hashes, MIME and paths. Use a disposable offline browser with no wallets, secrets or mounts, bounded memory and time, and inspected assets only. Check SVGs for scripts, references, foreignObject, fonts and viewBox. Log misses, console output, dimensions, colour profile and graphics backend; preserve alpha and letterboxing; verify something was painted before scoring.

Setup used: Puppeteer Core 23.11.1, HeadlessChrome 131.0.6778.0, device scale factor 1, viewport PNG, no crop or colour transform, wait for fonts. For the Art Blocks p5 work, `requestAnimationFrame` callbacks were drained at 20 ms steps with synthetic `performance.now` and `Date.now`, recording p5 `frameCount` 1 before input, one click at centre, then frames 3 and 6. Frame zero in a preliminary run was unusable.

| State (small size; large doubles both) | RGB count | Mean luma Y | Modal colour and area % | Scale Δ % | Time Δ % |
|---|---:|---:|---|---:|---:|
| Nouns #1, 320 × 320 | 9 / 9 | 186.820 / 186.820 | e1d7d5 54.785 / 54.785 | 0 | n/a |
| Art Blocks #0, 600 × 400, draw 1 | 1951 / 3395 | 219.181 / 219.418 | ffffff 77.945 / 78.138 | 12.3408 | 0 |
| draw 3 | 1943 / 3393 | 219.006 / 219.244 | ffffff 77.945 / 78.138 | 12.3021 | 21.9688 |
| draw 6 | 1917 / 3343 | 218.426 / 218.670 | ffffff 77.945 / 78.138 | 12.4763 | 22.0217 |
| Terraforms #1 SVG 388 × 560 | 394 / 383 | 31.797 / 31.801 | 1a1a1a 54.033 / 64.816 | 40.5477 | n/a |

All repeats had zero difference at both sizes. At 2400 × 1600 Squiggle #0 gave 6,315 RGB values and 3,004,670 opaque white pixels, matching the collector reference.

**Terraforms live HTML is hard to capture.** #1 embeds mode 3, time 1797674519, a 32 × 32 glyph loop, clock deltas and CSS 800 ms animations. With the synthetic clock, #1 and #2 gave uniform backgrounds at 0, 200, 400 and 800 ms even with fonts loaded (excluded). With native clocks, sequential screenshots at targets 300, 600, 900, 1200 ms showed frame differences of 31–38% against the first image at 388 × 560 and 17–31% at 776 × 1120; repeats differed from each other by 7.9050%, 5.2264%, 4.8214% and 1.4074% at the small size. Larger captures overran their targets by up to about 1.7 s, confounding scale and phase. **Use continuous timestamped playback, or validate replay per target.**

### 3.3 Animated files and video

Keep original bytes and digest; inspect streams, rotation, aspect, alpha, colour tags, duration, audio with [ffprobe][rff]; decode with [FFmpeg][rvideo], keeping composited frames and delays; pair frames with `best_effort_timestamp_time`; keep HDR separately; sample cuts, holds, loop seams; weight by display time.

```
ffprobe -v error -show_streams -show_format -of json work
ffprobe -v error -select_streams v:0 -show_frames -of json work
ffmpeg -v error -i work -map 0:v:0 -fps_mode passthrough -pix_fmt rgba frame%08d.png
```

Transport test only: three 600 × 400 PNGs piped into FFmpeg at an artificial 5 fps came back at 0.0, 0.2, 0.4 s, and the three extracted RGBA buffers equalled their inputs byte for byte. No authenticated video token, variable-rate stream, disposal-sensitive GIF, HDR conversion or audio sync was tested. Browser, GPU, DPR and arbitrary aspect-ratio equivalence were not verified. These tests do not calibrate edge, texture or copying thresholds.

---

## 4. Visual measurement method and its cohort results

Two independent cohort tests were run on Art Blocks served stills. They used different recipes and sizes; both are reported, and their numbers must not be mixed. **Both are generative stills from one platform, mostly 2020–2022, which confounds artist, process, canvas shape and preview convention.** There was no photography, AI, pixel PFP, 1/1 painting, Manifold or Transient Labs sample, no era balance, no independent project holdout, no human taste judgment, and no inter-reader agreement test.

### 4.1 Cohort A: eight outputs from each of eight projects (64 works)

Projects (ID × 1,000,000 + local number = token ID; fetched from `https://api.artblocks.io/token/{ID}` and `https://media.artblocks.io/{ID}.png`; 64 decodable PNGs, 64 distinct SHA-256 hashes, 64 matches to metadata URLs). Credits are the platform's strings, not wallet proof. Cohort A's labels come from platform descriptions and a contact sheet.

| Project ID · name | Credit | Scene and evidence | Script / static flag |
|---|---|---|---|
| 0 Chromie Squiggle | Snowfro | long-form anchor, coloured strokes | p5@1.0.0 / not static |
| 9 Ignition | ge1doot | 3D, hash-driven rotating structures | js / not static |
| 10 NimBuds | Bryan Brinkman | illustration, generated cloud characters | js / not static |
| 17 Spectron | Simon De Mai | time-based video, analog synthesizer research | js / not static |
| 24 Pixel Glass | kai | pixel treatment, subtle diagonal bands | js / static |
| 25 Pathfinders | luxpris | participatory drawing, viewer starts/stops brush | p5 / not static |
| 27 720 Minutes | Alexis André | time-based clock, radial forms | js / not static |
| 78 Fidenza | Tyler Hobbs | flow field, curved bands | p5 / static |

(Forty-eight API records had `is_static` false; only served stills were measured, so no frame times, interaction history or live-generator equivalence follows. Rate limiting: cached examples hit error 1015 on 14 metadata and 23 image requests, cleared on retry; no sustained rate estimate.)

**Recipe (experimental settings; Python 3.12, Pillow 13.0.0, NumPy 2.5.5, OpenCV 5.1.0 headless).** Take the first frame as RGBA8 assumed sRGB, composite over white, convert to RGB, resize the whole canvas with LANCZOS to long side 512 (and 256 for the "2" variants), and compute in float64:

- **A (dominant-colour footprint) and B (coverage by a small palette):** for each RGB channel use floor(value/32), concatenate the three digits in RGB order (777 = 224–255 in every channel), count pixels per bin, sort by count. A = 100 × largest bin ÷ pixels; B = share of the top three bins. Q uses 64-level bins.
- **E (sharp lightness breaks):** OpenCV grayscale, Canny(50,100, aperture 3, L2 gradient); E = 100 × fraction of non-zero edge pixels. Lo uses 25/50, Hi 100/200.
- **H (tonal variety):** Shannon entropy in bits of the 256-level grayscale histogram.
- **C (colourfulness):** Hasler and Süsstrunk (2003) M3 on 0–255 channels, u = R − G, v = (R+G)/2 − B; C = √(var u + var v) + 0.3 √((mean u)² + (mean v)²) ([paper][vH]).
- **K (where contrast sits) and L (mirror similarity):** d = |g − mean g|; K = 100 × Σd inside the central rectangle (pixel centres strictly between 25% and 75% of width and height) ÷ Σd everywhere. L = mean |g − horizontally flipped g| (low L suggests mirror symmetry or a uniform tone).

Medians of eight outputs per project at 512 px:

| Project | A | B | E | H | C | K | L |
|---|---|---|---|---|---|---|---|
| 0 Chromie Squiggle | 84.49 | 88.37 | 1.04 | 1.75 | 97.88 | 49.55 | 20.05 |
| 9 Ignition | 59.33 | 79.79 | 2.71 | 3.75 | 70.36 | 34.00 | 31.62 |
| 10 NimBuds | 33.88 | 74.09 | 4.23 | 5.16 | 111.86 | 39.75 | 16.29 |
| 17 Spectron | 33.79 | 60.43 | 1.92 | 6.28 | 58.13 | 27.38 | 76.02 |
| 24 Pixel Glass | 75.05 | 100.00 | 0.00 | 3.71 | 39.44 | 22.02 | 8.88 |
| 25 Pathfinders | 56.97 | 90.15 | 10.76 | 3.20 | 20.36 | 19.47 | 18.22 |
| 27 720 Minutes | 32.86 | 57.84 | 22.07 | 6.53 | 27.64 | 27.78 | 25.18 |
| 78 Fidenza | 40.29 | 78.00 | 8.64 | 4.61 | 58.71 | 26.68 | 46.20 |

Squiggle #0 re-measured natively matched the collector reference: 2,400 × 1,600, 6,315 distinct colours, 3,004,670 opaque white of 3,840,000 pixels (78.2466%). The 77.949% in the 512-px table includes near-white and resampling blends.

**Do the measures separate projects, and are they stable?** η² = variance of the eight project means ÷ variance across the 64 works; "drop one" removes one project at a time; ρ = Pearson correlation of midranks over 64 pairs; changes are absolute, in column units.

| Baseline → variant | η² base | η² drop-one range | η² variant | ρ | Median change | Max change |
|---|---|---|---|---|---|---|
| A → A at 256 | .634 | .471–.718 | .628 | .9902 | .490 | 14.735 |
| B → B at 256 | .670 | .571–.735 | .652 | .9805 | .639 | 12.202 |
| E → E at 256 | .767 | .719–.785 | .817 | .9792 | 1.996 | 11.802 |
| H → H at 256 | .802 | .714–.839 | .771 | .9541 | .103 | 1.200 |
| C → C at 256 | .352 | .242–.465 | .356 | .9997 | .311 | 2.931 |
| K → K at 256 | .785 | .635–.856 | .782 | .9963 | .120 | 1.455 |
| L → L at 256 | .746 | .526–.825 | .749 | .9990 | .146 | 1.471 |
| A → Q (coarser bins) | .634 | .471–.718 | .430 | .7283 | 3.478 | 42.649 |
| E → Lo thresholds | .767 | .719–.785 | .788 | .9813 | .073 | 6.288 |
| E → Hi thresholds | .767 | .719–.785 | .801 | .9839 | .293 | 15.026 |

Reading: tonal variety H and contrast location K separated projects best; C separated them least though its ranks were the steadiest across sizes. Squiggle's H spans 1.50–2.36 bits and K 45.02–54.81% (contrast gathered on a pale field), against Spectron's 5.13–6.88 and 20.85–31.17% (tone spread across the frame). Spectron and 720 Minutes both have high H but very different E. Pixel Glass has visible shading although all eight E values are zero. Pathfinders' C ranges from 0 to 160.77 within one drawing system, so one vivid preview is a poor description of a project. **Settings matter for single images:** on [720 Minutes #1](https://media.artblocks.io/27000001.png) merging bins moves A from 32.022 to 74.671% and higher edge thresholds move E from 33.966 to 18.941%; on [Pathfinders #3](https://media.artblocks.io/25000003.png) halving size drops A from 48.489 to 33.754% while E rises from 11.096 to 19.156%. A strong pooled rank agreement can hide big individual changes, so state the settings with every number.

**Per-work record (SHA-256 prefix of the PNG, then A, B, E, H, C, K, L at 512 px, then the three top colour bins).** Token = project × 1,000,000 + local number #0–#7, in order within each project.

```
Project 0   (Squiggle)
d25950575867 77.949 81.314 1.332 2.351 122.473 46.945 21.159 777=77.95 007=1.69 707=1.67
9cd3ee043031 83.774 90.281 0.969 1.535 110.188 49.410 14.865 777=83.77 070=4.27 072=2.23
3363d16f798b 84.885 88.788 1.055 1.734 97.451 49.695 22.672 777=84.88 700=2.03 770=1.88
f0a9f8951c52 84.247 87.958 1.032 1.758 101.288 53.766 18.932 777=84.25 037=2.04 470=1.67
f44a1b8c19f1 84.732 87.846 0.955 1.762 98.308 53.911 28.232 777=84.73 407=1.57 607=1.55
d2cc17f01e20 86.264 89.301 3.536 1.705 68.139 45.139 14.137 777=86.26 677=1.73 577=1.30
b30e575b5e66 86.927 89.713 0.918 1.496 91.454 54.815 17.795 777=86.93 702=1.62 570=1.17
2d6afc67cb43 80.267 81.359 2.368 2.363 89.604 45.017 32.586 777=80.27 767=0.60 705=0.49
Project 9   (Ignition)
73c3b76e35d8 61.699 76.361 3.211 3.583 61.950 30.151 53.242 000=61.70 777=7.43 200=7.24
aa8e8ef6ac99 53.726 78.111 1.676 4.261 107.018 41.848 30.574 225=53.73 772=16.91 333=7.47
b966c96d4763 65.495 77.999 1.349 3.254 82.638 46.082 8.498 245=65.50 531=6.26 321=6.25
330f2d68cc19 55.434 78.085 3.670 4.281 78.765 30.380 26.297 542=55.43 000=12.13 111=10.52
bcd0ef1ff62f 58.132 82.549 2.206 3.843 87.914 46.681 32.661 524=58.13 111=16.89 274=7.52
12b6bfa205ae 60.063 81.461 3.527 3.753 38.161 20.358 60.339 000=60.06 777=10.80 110=10.60
71ce3714ff75 58.589 81.652 4.647 3.738 38.895 28.278 78.573 000=58.59 777=14.84 120=8.22
4ff7e045f380 67.345 87.421 2.097 2.870 21.479 37.624 27.227 000=67.34 110=10.09 100=9.98
Project 10  (NimBuds)
cde4acf98a4e 30.940 70.768 4.038 5.174 43.184 42.990 15.591 665=30.94 777=20.34 766=19.49
fd10ab312c46 36.963 76.805 5.172 5.126 112.156 33.748 16.976 045=36.96 777=28.55 055=11.29
6b76bd4dcd18 31.223 70.986 3.766 5.057 41.997 42.815 16.989 665=31.22 777=22.97 766=16.79
eb7a99562015 33.289 73.975 4.191 5.447 114.554 39.462 12.860 045=33.29 055=21.67 777=19.01
8dcbb5369968 34.982 74.195 4.874 5.146 112.670 33.678 15.606 045=34.98 777=27.71 044=11.50
8b21a40b47b2 34.932 76.654 4.341 5.458 112.002 46.015 13.861 045=34.93 055=24.93 777=16.80
e89bb0cc59a2 34.463 75.891 4.265 5.305 111.710 39.942 20.449 045=34.46 777=22.33 055=19.10
87fe0b08ee68 30.323 70.298 3.851 5.096 44.208 39.563 18.019 665=30.32 777=22.63 766=17.34
Project 17  (Spectron)
23eabb1af986 49.200 67.050 1.742 6.004 49.572 21.011 103.978 000=49.20 115=10.89 667=6.96
ec6e2c04636d 40.736 64.146 2.862 6.191 52.751 26.798 88.270 000=40.74 446=15.80 221=7.61
40c1e73d1d57 24.846 59.877 2.080 6.371 38.223 26.204 71.316 777=24.85 000=22.72 666=12.31
b8e1cb96d77c 16.920 39.783 6.660 6.875 63.856 31.175 80.722 000=16.92 154=13.17 144=9.70
fb3fceecc9ba 26.845 60.991 1.756 6.438 89.471 28.539 65.876 551=26.85 000=25.81 225=8.34
12d087310c72 68.912 78.881 1.715 5.131 38.159 20.852 59.471 000=68.91 566=6.25 243=3.72
8e2dbd32118b 42.629 58.657 1.741 5.823 65.702 30.330 93.576 000=42.63 254=8.74 244=7.29
c559be15ae88 18.996 49.561 2.316 6.370 63.511 27.962 56.558 744=19.00 644=16.70 000=13.87
Project 24  (Pixel Glass)
bfa74ecc16f0 53.662 100.000 0.000 3.833 35.050 23.222 10.043 677=53.66 577=46.34 000=0.00
b6fc9e1cf38f 53.915 100.000 0.000 4.296 46.326 18.759 15.289 577=53.92 677=28.06 777=18.02
9d16b3c6d90c 82.080 100.000 0.000 2.537 33.335 25.430 7.721 567=82.08 577=9.99 677=7.93
dcec2ccc47f2 95.140 100.000 0.000 1.440 29.626 14.736 1.748 567=95.14 577=3.78 677=1.08
e8c0a5427754 76.001 100.000 0.000 3.545 39.573 28.053 7.256 577=76.00 677=24.00 000=0.00
2a1c3805406e 41.407 100.000 0.000 4.040 44.524 20.816 13.744 677=41.41 577=41.31 777=17.28
f52d1d5324da 75.513 100.000 0.000 3.829 39.297 23.884 5.875 577=75.51 677=24.49 000=0.00
074ad1d4a376 74.585 98.638 0.000 3.584 42.933 18.535 19.452 567=74.58 677=15.90 777=8.15
Project 25  (Pathfinders)
82d3be0a76c6 62.287 95.185 4.150 2.516 0.000 19.216 18.833 777=62.29 000=30.33 666=2.57
1f4742f7bc37 62.424 94.590 3.740 2.058 20.554 18.796 10.813 223=62.42 666=30.26 122=1.90
50028e782f61 57.061 90.487 10.824 3.763 0.000 19.460 28.031 777=57.06 000=30.27 666=3.16
5db6f3cce014 48.489 86.268 11.096 3.547 20.174 19.514 16.745 554=48.49 111=30.28 655=7.50
461fcda3a9f2 56.882 89.820 10.863 3.614 34.302 19.499 23.915 000=56.88 756=30.40 433=2.54
5b54276ed8a7 56.376 89.554 10.978 3.098 160.766 19.473 20.670 507=56.38 777=30.51 617=2.67
756cbcb61459 55.374 89.439 10.702 3.296 94.758 19.473 12.857 316=55.37 665=29.60 326=4.46
5d5e8fcac549 64.074 95.671 4.191 2.346 0.000 18.788 17.600 777=64.07 000=29.66 666=1.94
Project 27  (720 Minutes)
fc73aae14a18 6.120 16.909 29.444 7.300 56.744 24.799 38.471 223=6.12 422=5.49 112=5.30
78829d31a876 32.022 65.622 33.966 6.592 17.038 30.205 26.393 000=32.02 111=23.98 011=9.62
75da533c6b64 25.263 36.084 15.894 7.364 86.404 28.277 45.497 000=25.26 110=5.82 001=5.00
b82a8088bfd3 48.857 62.103 14.029 5.164 28.281 36.908 13.652 000=48.86 111=7.36 112=5.88
7331a174a561 57.183 70.005 14.733 4.642 27.001 25.838 16.866 000=57.18 100=6.72 211=6.10
60c8269af9e4 33.689 53.582 28.246 6.622 25.163 27.281 23.972 000=33.69 111=10.58 001=9.31
36239d89373f 84.536 88.608 8.279 3.672 13.233 44.365 16.344 000=84.54 111=2.60 100=1.48
184f90796a25 30.686 50.321 28.796 6.460 44.827 24.717 28.373 000=30.69 100=10.69 110=8.94
Project 78  (Fidenza)
2f1780687ef1 37.699 65.577 12.455 4.934 40.575 29.276 63.167 343=37.70 776=17.73 121=10.14
550b176fc964 26.304 49.646 9.806 5.021 94.877 24.497 65.962 124=26.30 766=12.96 566=10.38
16084715ffb2 75.191 94.965 8.464 2.685 39.968 20.873 56.133 777=75.19 124=16.08 134=3.69
05b0495e2e0e 44.366 56.307 7.100 4.508 78.762 34.015 41.462 355=44.37 763=6.21 211=5.73
050ca0ec2b4c 39.629 78.622 6.171 4.719 52.158 27.231 49.544 776=39.63 242=30.29 766=8.70
c5136eae6cd0 43.834 78.465 9.410 3.919 65.269 26.138 27.495 777=43.83 667=24.34 763=10.29
d85c41253522 27.378 77.534 8.821 4.975 105.130 24.463 42.851 001=27.38 622=25.85 623=24.31
d97406356a82 40.956 90.948 2.181 3.331 47.137 30.347 18.555 776=40.96 777=37.88 755=12.11
```

### 4.2 Cohort B: seven projects, mostly from the newer core (a second, independent recipe)

Inventory (cores: V0 = 0x059e…c3a, V1 = [0xa7d8d9ef8d8ce8992df33d8b8cf4aebabd5bd270](https://etherscan.io/address/0xa7d8d9ef8d8ce8992df33d8b8cf4aebabd5bd270#code), 24,451 bytes, prefix d040bffb17ee1ae8):

| Project | Core | Token IDs | Native PNG |
|---|---|---|---|
| Chromie Squiggle | V0 | #0–7 | 2400×1600 |
| Ringers | V1 | 13000001–08 | 2400×2400 |
| Archetype | V1 | 23000001–08 | 2400×2400 |
| Subscapes | V1 | 53000001–08 | 2400×2400 |
| Fidenza | V1 | 78000001–40 | 2000×2400 |
| Meridian | V1 | 163000001–08 | 1350×2400 |
| Automatism | V1 | 281000001–08 | 1920×2400 |

**The totals in that result conflict.** The introduction says 94 stills from 8 projects; the inventory names 7 projects; the validation paragraph says 7 × 8 = 56 plus 32 more Fidenza = 88, which also matches the listed ranges. The 6-work difference is unexplained, no per-image file or script accompanies it, and nothing here "repairs" the conflict. Treat 94 as the reported download and scale-test denominator only; the balanced 56 and Fidenza trait comparisons have their own samples. These numbers were transcribed, not recomputed.

Recipe (Node v24 with pngjs and zlib): RGBA over white, box average to long side 512 (and 256); colour bins 4 bits per channel (ground = top-bin share; palette_n95 = bins to cover 95%); HSV saturation, achromatic = S<0.15 or V<0.15; hue 12 families of 30°; hue spread = 1 − |mean unit hue vector|; colourfulness as above; luma 0.299R+0.587G+0.114B, mean = key, SD = contrast, entropy over 256 bins; edges = 3×3 Sobel ÷ 8 with magnitude > 20; orientation = gradient angle mod 180°, axis share within ±10° of 0° or 90°, orientation entropy over 18 bins normalised by log₂ 18; grain = mean |4-neighbour Laplacian| over pixels with Sobel ≤ 20; compression = deflate level 9 bytes ÷ raw RGB bytes (nearest sampling at 512 px; an exception to the box average). Sobel replaced the Canny test of Cohort A and of the collector reference, so **do not compare an edge fraction here with an E value above as one statistic**.

Medians [min–max] per project at 512 px:

| Project (credit) | Colourfulness | Achromatic share | Ground share | Entropy (bits) | Edge fraction | Grain | Compression |
|---|---|---|---|---|---|---|---|
| Chromie Squiggle #0–7 (Snowfro) | 98 [68–123] | .85 [.78–.87] | .85 [.78–.87] | 1.69 [1.43–2.36] | .019 [.005–.035] | 0.27 [0.18–6.0] | .035 [.031–.155] |
| Ringers (D. Cherniak) | 8.9 [1.9–19.4] | .996 [.979–1] | .62 [.52–.85] | 1.18 [.67–1.32] | .036 [.011–.070] | 0.06 [0.03–0.13] | .009 [.003–.015] |
| Archetype (K. Golid) | 85 [64–132] | .13 [.06–.74] | .34 [.19–.54] | 3.44 [2.70–4.07] | .229 [.169–.257] | 5.2 [3.4–7.4] | .056 [.051–.069] |
| Subscapes (M. DesLauriers) | 45 [20–69] | .79 [0–.84] | .78 [.76–.84] | 2.21 [1.83–2.64] | .099 [.048–.156] | 13.4 [9.3–16.4] | .107 [.047–.147] |
| Fidenza #1–8 (T. Hobbs) | 71 [40–104] | .32 [0–.79] | .42 [.26–.74] | 3.64 [1.67–4.57] | .126 [.007–.156] | 2.9 [0.4–4.9] | .066 [.032–.255] |
| Meridian (M. DesLauriers) | 67 [0–106] | .29 [0–1] | .32 [.22–.47] | 5.43 [4.97–6.59] | .203 [.074–.318] | 26.7 [12.9–38.1] | .378 [.154–.685] |
| Automatism (Yazid) | 64 [0–113] | .47 [.06–1] | .62 [.46–.86] | 2.23 [1.12–3.66] | .123 [.057–.447] | 0.99 [0.22–2.07] | .055 [.025–.120] |

Colourfulness bands per project (nearest anchor): Ringers 4 "not", 4 "slightly"; Subscapes 5 "averagely", 2 "quite", 1 "slightly"; Fidenza #1–8 3 "highly", 3 "averagely", 1 "quite", 1 "extremely"; Archetype 3 "extremely", 3 "highly", 2 "quite"; Squiggle 5 "extremely", 2 "highly", 1 "quite"; Meridian one or two in each band from "not" to "extremely"; Automatism 2 "not", 1 "slightly", 2 "quite", 1 "highly", 2 "extremely". Squiggle's grain range is more precisely 0.18–6.02 and Fidenza's 0.42–4.92.

**Separation (η², 56 balanced works):** grain 0.90, entropy 0.86, ground share 0.77, compression 0.70, luminance contrast 0.62, edge fraction 0.58, colourfulness 0.53, hue spread 0.31, palette size 0.20. A leave-one-out nearest-centroid test on 11 z-scored measures assigned **46 of 56** to the correct project (chance 8/56); the 10 misses were 5 Automatism, 4 Fidenza and 1 Meridian. This tests separation inside this list only; it is not an artist classifier and says nothing about unseen projects or taste. Compression correlates with entropy (ρ 0.82), grain (0.83) and edge fraction (0.47) (n=56), so do not count them as independent evidence.

**512 versus 256 px (reported on all 94):**

| Measure | Rank ρ | Median relative change |
|---|---|---|
| colourfulness | 0.995 | 1.8% |
| mean saturation | 0.998 | 1.6% |
| achromatic share | 0.996 | 1.8% |
| hue spread | 0.998 | 1.2% |
| contrast | 0.995 | 2.3% |
| ground share | 0.988 | 5.7% |
| orientation entropy | 0.948 | 2.1% |
| axis share | 0.972 | 6.8% |
| entropy | 0.991 | 14.8% |
| palette size | 0.959 | 41.9% |
| edge fraction | 0.901 | 74.5% |
| grain | 0.911 | 99.8% |

Seven of 94 works changed colourfulness band when the analysis size halved. **Colour, tone and contrast measures are scale-steady; edge fraction, grain and palette size are not and must be quoted with their size.**

**Do the project's own trait labels agree with the pixels?** (checks, not human ratings): Ringers "Background White, Body Black": #f8f8f8 dominant in 8/8 at share .52–.85, colourfulness 1.9–19.4, achromatic .979–1.0. Meridian "Chromaticity" (n=8): Polychrome separates by hue spread (.524, .713) while Monochrome (0, undefined) and Duochrome (0, .236, .356, .456) overlap; token 163000001 has colourfulness 65.6 at spread 0 (a hue can be strongly saturated at zero spread). Fidenza "Have Margin": median ground .423 (Yes) vs .337 (No), n = 20/20, direction agrees but does not establish the 0.5 rule. Fidenza "Density" (n=38: High 27, Medium 8, Low 3): Spearman ρ with edges 0.18, ground −0.32, entropy 0.00, compression −0.14: weak. "Soft Shapes": grain 3.47 (Yes) vs 2.90 (No), n=9/31. "Shape Angles": axis share .894 for the single Sharp vs median .256 (n=39 Curved). The chance axis share is .222; Archetype scores 0.04–0.18, Ringers 0.25–0.69, Squiggle 0.38–0.55, so the last two ranges overlap and "Squiggle above Ringers" is not established. Orientation entropy: Archetype 0.63–0.74 versus Fidenza 0.16–0.99.

**Tonal-measure caution on the literature.** The Hasler & Süsstrunk 2003 colourfulness anchors (not 0, slightly 15, moderately 33, averagely 45, quite 59, highly 82, extremely 109; reported from 7 categories, 20 non-expert viewers, 84 natural images) came from a source that failed recheck. Even if right, they were calibrated on natural photographs, not on flat fills or small vivid marks on white. Use the anchors as labelled rank bands only.

### 4.3 What to carry into a taste reading

- Start with H (tonal variety) and K (where contrast sits); report colourfulness and open ground separately. A vivid image can have a very large white ground (Squiggle: 78% white yet C ≈ 98).
- Quote the measurement's settings next to each value; never compare two recipes' numbers.
- Do not turn an artist's process trait into a pixel threshold, and do not convert metrics to preference without a visible-alternatives comparison.
- No inter-reader agreement was measured. Proposed (not done): two readers, a fixed rubric, Cohen's κ.

---

## 5. Plain words for the look

Four levels of evidence. Use the words at the level the evidence supports.

| Level | Words | Required qualification |
|---|---|---|
| A: steady ranks | colourfulness band; black-and-white; hue concentration; light or dark key; contrast; open ground | give the value, coverage and scale |
| B: fixed-scale comparison | busy or sparse (edge fraction); detail (entropy or compression); flat or textured (grain) | state scale, statistic and comparison set; compression is a byte ratio and perceived complexity is untested |
| C: interpretation | geometric or organic; figurative or abstract; subject; implied movement | name a region, an observable cue and a counter-reading; attribute artist labels; keep observed animation in a separate field |
| D: opinion | beautiful, strong, harmonious, generic, good palette | quote the consenting holder or a critic; no pixel test establishes liking |

Operating rules (they describe vocabulary, not preference):

- "Black-and-white" = achromatic share ≥ 0.95. Name a hue family only if at least 10% of pixels are chromatic (otherwise Ringers could be called yellow from under 2.1% of its pixels). Hue spread is undefined without chromatic pixels.
- "Open ground" = dominant colour bin ≥ 0.5 of the canvas. Name the colour and check where it is: a large area of one colour could also be a figure. The number measures dominance, not negative space.
- "Colourful" means the nearest anchor (not / slightly / moderately / averagely / quite / highly / extremely) and the number, with the scale.
- Keep measured density apart from generator parameters; no general cutoffs for busy, textured, dark or high-contrast exist. Prefer comparing with the visible alternatives.
- Describe a series' appearance independently of "generative", which is a process.
- Motion words (slow, fast, looping, evolving, pauses) need real time samples, parameters and interaction records, not poster frames. "Rule-visible", "materially simulated" and "participatory" need script, score or action evidence; a simulation is not camera capture and ownership is not participation.
- Words such as sparse/packed, even/varied width, warm/cool, restrained/varied palette need a fixed crop and background; metadata density (for example a trait called "Density") is not pixel area, and "Curved" trait labels do not guarantee visibly curved paths (145 of 999 Fidenza rows combine Curved with Turbulence None, which the artist describes as straight paths).

Future validation (a repair plan, not completed): predeclare public works across the intended scenes, authenticate media, specify preprocessing and frame sampling, compare metrics with independent human descriptions, test resolution, background and frame sensitivity, and disclose failed fetches and renders.

---

## 6. Creator attribution and its checked examples

### 6.1 The rule

Key every record by chain, contract, token ID and block. Save the code answer and any proxy or clone implementation at creation and at the observation block. Follow the version's mapping from token to release, parent media or project. Give separate columns to: recorded creator, project artist string, metadata author, deployer, extension, controller, operator, minter, holder, royalty recipient. Keep disagreements visible. Payment or EIP-2981 routing alone cannot support an artist credit. Record the evidence level in words: "project credit at block", "platform credit only", "creator field changed", "address unlinked", "unknown". A matching name, administrative control or ENS result is never proof of authorship, copyright or legal identity. A single generic `creatorOf(tokenId)` rule is unsupported. Compare [ERC-7015](https://ercs.ethereum.org/ERCS/erc-7015) (status and adoption unchecked) and [EIP-5375](https://eips.ethereum.org/EIPS/eip-5375).

### 6.2 Checked examples (public projects)

Reads used `cast call … --block 26663726` on PublicNode; code at each address was non-empty and the zero address returned `0x`.

| Address | Label | Onchain evidence |
|---|---|---|
| [0x059edd72cd353df5106d2b9cc5ab83a52287ac3a](https://etherscan.io/address/0x059edd72cd353df5106d2b9cc5ab83a52287ac3a#code) | Art Blocks first core (V0) | `name()` "Art Blocks", `symbol()` "BLOCKS", `owner()` reverts, `nextProjectId()` 3; `projectDetails(0)` = "Chromie Squiggle", artist "Snowfro", license "NFT License", dynamic true; project 1 = "Genesis", artist "DCA"; project 2 = "Construction Token", artist "Jeff Davis". Source verified (Sourcify match). |
| [0xa7d8d9ef8d8ce8992df33d8b8cf4aebabd5bd270](https://etherscan.io/address/0xa7d8d9ef8d8ce8992df33d8b8cf4aebabd5bd270#code) | Art Blocks second core (V1) | `nextProjectId()` 374; `projectDetails(78)` = "Fidenza", artist "Tyler Hobbs", website tylerxhobbs.com, license "CC BY-NC 4.0", dynamic true; `projectDetails(100)` = "CENTURY", artist "Casey REAS", website reas.com; projects 0 and 1 return empty strings |
| [0xFc29813Beeb3c7395C7A5f8dfC3352491D5ea0E2](https://etherscan.io/address/0xFc29813Beeb3c7395C7A5f8dfC3352491D5ea0E2#code) | Manifold ERC-1155 burn-redeem extension (V5) | code present; `owner()` = 0x7eF0d682280193fB1fb8dc6174F8A0C5Bc4F02B0, which has no reverse ENS name; `name()` reverts; Sourcify match |
| [0xea573d90cfd624bed1344a7a7eb44785ae1ad540](https://etherscan.io/address/0xea573d90cfd624bed1344a7a7eb44785ae1ad540#code) | Transient Labs implementation | code present; `owner()` = zero address; `name()` empty; Sourcify match |
| [0x079e23352721084561fb241593d16a4e6f548a97](https://etherscan.io/address/0x079e23352721084561fb241593d16a4e6f548a97#code) | Transient Labs earlier implementation | code present; owner zero; name empty |
| [0xb932a70a57673d89f4acffbe830e8ed7f75fb9e0](https://etherscan.io/address/0xb932a70a57673d89f4acffbe830e8ed7f75fb9e0#code) | SuperRare V2 | code present; Sourcify match |
| [0x2a46f2ffd99e19a89476e2f62270e0a35bbf0756](https://etherscan.io/address/0x2a46f2ffd99e19a89476e2f62270e0a35bbf0756#code) | MakersTokenV2 (MakersPlace) | code present; the auction lot for Beeple's EVERYDAYS points here |
| [0x00000000000C2E074eC69A0dFb2997BA6C7d2e1e](https://etherscan.io/address/0x00000000000C2E074eC69A0dFb2997BA6C7d2e1e#code) | ENS registry | code present |
| [0xa58E81fe9b61B5c3fE2AFD33CF304c454AbFc7Cb](https://etherscan.io/address/0xa58E81fe9b61B5c3fE2AFD33CF304c454AbFc7Cb#code) | ENS reverse registrar (tentative label, role unverified) | code present |
| [0x0BC3807Ec262cB779b38D65b38158acC3bfedE10](https://etherscan.io/address/0x0BC3807Ec262cB779b38D65b38158acC3bfedE10#code) | Nouns DAO executor | code present; reverse lookup reverts |
| [0x9c8ff314c9bc7f6e59a9d9225fb22946427edc03](https://etherscan.io/address/0x9c8ff314c9bc7f6e59a9d9225fb22946427edc03#code) | Nouns token | code present |
| [0xb47e3cd837dDF8e4c57F05d70Ab865de6e193BBB](https://etherscan.io/address/0xb47e3cd837dDF8e4c57F05d70Ab865de6e193BBB#code) | CryptoPunks market | code present |
| [0xd4e4078ca3495DE5B1d4dB434BEbc5a986197782](https://etherscan.io/address/0xd4e4078ca3495DE5B1d4dB434BEbc5a986197782#code) | Autoglyphs | code present |

`projectDetails(uint256)(string,string,string,string,string,bool)` returns name, artist string, description, website, license and dynamic flag. **`artistAddress(uint256)` reverted on the first core for 0, 1, 2 and on the second core for 0, 1**: only that selector and those IDs were tested, and no such call was made for Fidenza, so it cannot be generalised to "Art Blocks never links an artist to a wallet". The two Art Blocks cores were named differently by different investigators ("V0/V1" vs "first/second core"); this report uses the addresses. The project number is `floor(token ID / 1,000,000)` and is not unique across cores.

A separate code length check on the two Art Blocks cores at block 26,663,687: first core 24,342 bytes (prefix b42bf52f57345634), second core 24,451 bytes (prefix d040bffb17ee1ae8).

**What those checks do and do not establish.** Credit strings (Snowfro, DCA, Jeff Davis, Tyler Hobbs, Casey REAS) are project credits at a block; the corresponding web pages ([Squiggle](https://artblocks.io/project/0), [Fidenza](https://artblocks.io/collection/fidenza-by-tyler-hobbs)) pair the same titles and names. **No wallet is assigned.** The investigators found no verified creator example for a Manifold creator instance, for a Transient Labs clone, or for a shared contract, and no general address-to-artist mapping for them.

### 6.3 Leads for each platform family (unverified; from a lane whose seven source rechecks failed)

None of these produced a successful code or token attribution call; every address here is **unverified** and must not be used for a live attribution without a code check and token-specific evidence. The investigator's own `eth_getCode` attempts returned HTTP 403 from Cloudflare, PublicNode and LlamaRPC. The listed hypotheses are what to test, not results:

| Family | Lead | What to test |
|---|---|---|
| Manifold Creator Core | [announcement, 2021-05-25](https://manifoldxyz.substack.com/p/manifold-creator); explorer-listed [0xE7d3982E214F9DFD53d23a7f72851a7044072250](https://etherscan.io/address/0xE7d3982E214F9DFD53d23a7f72851a7044072250) | read the contract's own source/events; the contract owner and royalty receiver are not the artist. The burn-redeem core is [read](https://raw.githubusercontent.com/manifoldxyz/creator-core-extensions-solidity/main/packages/manifold/contracts/burnredeem/BurnRedeemCore.sol): instance has a creator, burn set, remaining capacity, time bounds, cost |
| Transient Labs clones | [repository](https://github.com/Transient-Labs/tl-creator-contracts/); Story contract [0x5987CB4f9DB9a1765FD3F4A824D585EC01314dbe](https://etherscan.io/address/0x5987CB4f9DB9a1765FD3F4A824D585EC01314dbe) | repository documents roles, approved mint contracts and token-level artist data; determine clone version and the token's artist field; an admin can act for the creator without being the artist |
| Zora creator contracts | [event docs](https://github.com/ourzora/zora-docs/blob/main/docs/smart-contracts/creator-tools/events.mdx) | for ERC-1155 `setupNewToken` read the documented originating user, not `msg.sender` (which may be a premint executor) |
| OpenSea Shared Storefront | [0x495f947276749ce646f68ac8c248420045cb7b5e](https://etherscan.io/address/0x495f947276749ce646f68ac8c248420045cb7b5e) (code 17,141 bytes, prefix 4c51c86ae35804fa, confirmed separately) | the deployer is not the artist; attribute from the token's creation transaction and token-specific metadata |
| Rarible shared contracts | [registry](https://docs.rarible.org/reference/contract-addresses): ERC721Rarible 0xc9154424B823b10579895cCBE442d41b9Abd96Ed, ERC1155Rarible 0xB66a603f4cFe17e3D27B87a8BfCaD319856518B8 | the registry names implementations, not the artist of any work |
| SuperRare | [whitepaper docs](https://docs.superrare.com/whitepapers/master/the-rare-token) | `tokenCreator` needs the actual ABI; treat as the recorded creator, distinct from payout |
| Foundation | proxy [0x3b3ee1931dc30c1957379fac9aba94d1c48a5405](https://etherscan.io/address/0x3b3ee1931dc30c1957379fac9aba94d1c48a5405#code) (2,261 bytes) | resolve the implementation and version at the time; a proxy administrator is not the creator |
| KnownOrigin | KODA [0xFBeef911Dc5821886e1dda71586d90eD28174B7d](https://etherscan.io/token/0xFBeef911Dc5821886e1dda71586d90eD28174B7d) | indexed ABI shows `getDigitalMedia` and a media `creator`; map the release token to the parent media first |
| MakersPlace | MAKERS NFT [0x2963ba471e265e5f51cafafca78310fe87f8e6d1](https://etherscan.io/token/0x2963ba471e265e5f51cafafca78310fe87f8e6d1) | a `ChangedCreator` event exists in the indexed ABI; compare the creation event with the current field |
| Async Art | [0xb6dae651468e9593e4581705a09c10a76ac1e0c8](https://etherscan.io/token/0xb6dae651468e9593e4581705a09c10a76ac1e0c8) | map the release to its parent digital media; explorer names a proxy implementation that must be considered |
| Highlight | [tutorial 2023-04-29](https://www.youtube.com/watch?v=Ze0zsnazsfM) | the tutorial establishes no token-level creator rule |

Other checked shared-contract cases where the contract is shared but the work credit is specific:

- **BrainDrops**, [0xdfde78d2baec499fe18f2be74b6c287eed9511d7](https://etherscan.io/address/0xdFDE78d2baEc499fe18f2bE74B6c287eED9511d7) (24,575 bytes at block 0x196db30): `tokenIdToProjectId(3000308)` (selector 0x1b689c0b) → 3; `projectDetails(uint256)` (0x8dd91a56) for 1, 2, 3 → "Brain Loops", "podGANs", "Genesis", each with an **empty artist string**. The series credit (Claire Silver, "Genesis") comes from the Verse series page, not from the contract; never propagate the artist to the contract.
- **SuperRare legacy contract** [0x41a322b28d0ff354040e2cbc676f0320d8c8850d](https://etherscan.io/address/0x41a322b28d0ff354040e2cbc676f0320d8c8850d) (6,493 bytes): `tokenURI(380)` returned a Pixura IPFS URL whose JSON matches the [Christie's lot](https://onlineonly.christies.com/s/future-frequencies-explorations-generative-art-fashion/ai-generated-nude-portrait-7-frame-190-5/189356) (name, year 2018, createdBy Robbie Barrat). Token 380 is not frame 190; token number differs from the frame number.
- **Art Blocks Engine, "I." by Ryley**: [0x00000000559ca3f3f1279c0ec121c302ed010457](https://etherscan.io/address/0x00000000559ca3f3f1279c0ec121c302ed010457) (21,654 bytes), reached through a 45-byte proxy [0x000000a35301fa5784e820f489003ffcffdc69a6](https://etherscan.io/address/0x000000a35301fa5784e820f489003ffcffdc69a6) whose bytecode embeds the implementation address; `projectDetails(0)` → "I.", artist string "ryley-o.eth".
- **Sotheby's lots on shared or artist contracts**: Menkman's JPEG from A Vernacular of File Formats, [0xbd81ee52d98165025a70c3162c322d1fb5e07459](https://etherscan.io/address/0xbd81ee52d98165025a70c3162c322d1fb5e07459#code) (298 bytes), token 1; Rainisto's Photographic Exploration #1, [0xc663dd4c6fbcc80bfcfd584c8ba8bfd95990ca41](https://etherscan.io/address/0xc663dd4c6fbcc80bfcfd584c8ba8bfd95990ca41#code) (298 bytes), token 39; Aversano's Three of Cups on the shared storefront (artist label not on the contract).

---

## 7. From an address to a public credit

Conservative rule for a wallet-to-name claim: the name resolves forward to the address, the address resolves back to the name (using [ENS primary names](https://docs.ens.domains/web/reverse)), and the artist or platform publishes the **full matching address**; to attach the claim to a work, add matching project or token evidence. This is a reporting rule; artists need not use ENS. A dated signed statement could also show control (proposal, untested). Keep the original pseudonym and separate collaborator or label credits.

Name tests ran at the latest block on 19 Dec 2026 (`cast resolve-name`, `cast lookup-address`, PublicNode, no block option), so **never project them back to a sale**. Of 29 names probed: 19 resolved (10 forward and reverse agree, 3 reverse mismatch, 6 forward only), 2 returned the zero address, 8 did not resolve. These are probes, not a population rate; individual address strings are omitted to avoid naming personal wallets.

| Outcome | Names |
|---|---|
| Forward and reverse agree | snowfro.eth, xcopy.eth, tylerxhobbs.eth, zancan.eth, mattdesl.eth, ciphrd.eth, sartoshi.eth, pak.eth, superrare.eth, zora.eth |
| Different reverse name | nounsdao.eth, dmitricherniak.eth, rhea.eth |
| Forward only | foundation.eth, transientlabs.eth, larvalabs.eth, fxhash.eth, erickcalderon.eth (no reverse resolver), verse.eth |
| Zero address | artblocks.eth, ensdao.eth |
| Failed to resolve | beeple.eth, qubibi.eth, manifold.eth, mrdoob.eth, beeple-crypto.eth, jeffcrypto.eth, refik.eth, kjetil.eth |

Per-case reading: XCOPY's [SuperRare page](https://superrare.com/xcopy) shows a truncated address whose visible ends agree with the ENS result, but the middle was not visible, so it stays "platform credit only". Snowfro and Tyler Hobbs: credit by project string, wallet unlinked under the strict rule (Hobbs's site gave no wallet link). ENS agreement alone supplies no verified work for zancan, mattdesl, ciphrd, sartoshi or Pak; treat Pak as a handle. The collector reference lists zancan, qubibi and Jonathan Chomko as separate credits in a [Verse](https://verse.works/) exhibition context; no member-to-wallet mapping or collective identity follows. An unresolved name cannot erase a documented work credit. The API checks of Manifold and Foundation APIs failed to connect, and the Art Blocks API and an OpenSea article returned HTTP 403 for one investigator (while another reached the Art Blocks token path); the earlier Etherscan free-tier figures (3 per second, 100,000 per day) remain unconfirmed.

---

## 8. Collecting modes (1/1, editions, open editions, long-form outputs) and what each says

Reconstruct the decision before counting works. For each acquisition record distribution, transition, decision-maker, visibility and choice unit; labels can coexist (Checks goes from identical timed copies to individually initialised outputs: keep both stages). The readings assume voluntary participation and give no calibrated motive, wealth, loyalty or aesthetic score.

| Mode | How to detect it | What a documented choice supports |
|---|---|---|
| Token identity | [ERC-721][l721]: follow Transfer from creation to destruction; reconcile constructor assignments; group serial IDs by documented work | a unique ID alone leaves edition form unknown |
| Quantity | [ERC-1155][l1155]: expand TransferSingle and zipped TransferBatch; sum from zero for minted and subtract to zero for circulating; report minted, outstanding and authorised ceiling separately | a surviving singleton can be an edition remnant |
| 1/1 | require a documented unique work plus token mapping and provenance; check per-work ceilings, parallel editions, proofs; check auction terms, offer or private sale | a targeted acquisition after viewing supports interest in that work. [Interviews 2022-11-03][s9] describe both exclusivity appeal and reasons to value shared works; the preference is unresolved. Example: EVERYDAYS: THE FIRST 5000 DAYS, [Christie's lot, minted 2021-02-16][s15], token 40913, on MakersTokenV2 (code 16,701 bytes, Keccak `0x2e549248…3682` at block 19,000,000); `tokenURI(40913)` = `ipfs://ipfs/QmPAg1mjxcEQPPtqsLoEcauVedaeMH81WXDPvPx3VC5zUz` (pointer only). Chain of title untested; an auction bid cannot be read from the mint cost. |
| Limited edition | same documented work, multiple authorised copies, finite limit set before sale; check serial range, reserved allocation, phases, price tiers, admin paths ([Zora source][s10]) | a chosen copy supports the image once; a cap on different images only bounds a series; extra copies may serve gifting or resale |
| Open edition | confirm no effective numerical ceiling at launch; split timed from indefinitely open; record per-buyer limits, allowlist, start, end, price and changes ([Zora][s10]; [Decrypt, 2023][s7] on affordable access, speculation and game incentives) | a chosen visible copy counts even if widely available; neither low price nor quantity isolates support; a work common to the whole edition shows no variation to estimate preference |
| Long-form outputs | [Art Blocks V3 docs][s5]: project = floor(token ID ÷ 1,000,000), invocation = remainder; check project maximum and actual invocations apart from minter allocation, sale clock, price curve | blind entry supports the system; [Hobbs 2021-08-06][s6] stresses variety, unity and quality without skipping outputs; test the generator across its range before showing a highlight |
| Collector-curated output | [QQL design essay, 2024-04-09][s12]: check who submitted or approved a previewed seed apart from who bought a mint right | a verified selection can inform composition; the pool actually seen may be unknowable |
| Curated box | obtain the curator's manifest, pack cap, sale and reveal windows, bundle price, opener and allocation | a sealed pack supports interest in the offer; count individual picks only when separable (a decision rule proposed from the PFP method) |
| Subscription | [6529 Memes documentation][s3]: phase eligibility, funded balance, automatic delivery, manual opt-in | auto mode supports programme participation; a documented card-specific opt-in after preview can support image choice; a missed phase is not rejection |
| Burn-redeem | [Manifold BurnRedeemCore][s11]: creator, instance, burn set, quantity, capacity, time bounds, cost, fees; link inputs, authorisation, resulting mint | willingness to surrender specific rights for an outcome; do not infer dislike of the input or love of an unseen result |
| Checks Originals | [project](https://checks.art), [verified source](https://sourcify.dev/server/v2/contract/1/0x036721e5A769Cc48B3189EFbb9ccE4471E8A48B1?fields=sources): `mint(uint256[],address)` checks ownership or approval, burns the Edition ID, sets day, epoch and seed, mints the same ID; the recipient can differ from the caller | a choice to transform is distinct from choosing final pixels |
| Physical pairing | [ERC-5791][s2] (created 2022-10-17): ChipSet, tokenIdFor, chip-authorised transfer | pairing supports a link to a chip, not condition, shipment or legal title |
| Physical bundle | lot terms or issuer registry, object serial, claim window, price including fulfilment ([Christie's HUMAN ONE, 2021-10-28][s14]) | a fulfilled choice can justify designing for a room or object; a token alone cannot |
| Repeat support | [Colavizza et al., v2 2022-11-14][s4]: concentrated seller–buyer ties across NFT art galleries | market-level evidence for testing recurrence by credited artist; no mode-specific cutoff; distinguish seller from artist |

**Checks and open-edition terms (checked at specific blocks).** Checks Originals contract [0x036721e5A769Cc48B3189EFbb9ccE4471E8A48B1](https://etherscan.io/address/0x036721e5A769Cc48B3189EFbb9ccE4471E8A48B1#code): 24,474 bytes, Keccak `0x96712bc5…4176` at block 19,000,000; first code appears at block 16,615,226 (2023-02-12 21:00:35 UTC). Checks Editions [0x34eEBEE6942d8Def3c125458D1a86e0A897fd6f9](https://etherscan.io/address/0x34eEBEE6942d8Def3c125458D1a86e0A897fd6f9#code): 843 bytes at blocks 16,330,000, 16,350,000 and 19,000,000, Keccak `0x27a58e42…1105`. `editionChecks()` (0x8e46d95a) on the Originals contract at block 19,000,000 returned the Editions address. `saleDetails()` (0x3474a4a6) on the Editions contract: at block 16,330,000 public sale active = 1, price 6,600,000,000,000,000 wei (0.0066 ETH), public start 1672766898 and end 1672853400 (2023-01-03 17:28:18 to 2023-01-04 17:30:00 UTC), total minted 6,813, maximum supply 18,446,744,073,709,551,615 (2^64 − 1); at 16,350,000 sale inactive, total minted 16,031 (matching the project's published count), same maximum. The maximum stays 2^64 − 1 even after the public window closed. A deadline, an observed last mint and an irreversible ceiling are three different facts; the investigators neither found a finalisation transaction nor established the historical proxy implementation. [Zora's source][s10] uses a uint64 maximum for open issuance and a separate finalise step; do not export that constant to another contract. Rates: PublicNode demanded a personal token for historical calls, dRPC returned code 15 on some sale reads, 1RPC reported pruned state at blocks 16,328,000 and 19,000,000 for the Editions contract.

Replication fields: block and transaction order, contract version, token and work IDs, quantity, counterparty role, decision time, reveal time, currencies, evidence URLs. Several changes in one block need ordered logs and calls. A pack's price stays at pack level; a zero-value delivery can follow prepayment; unknown stays unknown.

**What the records do not give.** No transaction census, no individual histories, no holding-period estimate; no verified limited-edition deployment, box manifest, subscription ledger, Manifold instance or long-form seed transaction was reconstructed; HUMAN ONE's chain deployment, chip and redemption were not verified. Do not apply later standards to early custom contracts without inspecting them.

---

## 9. Choice within long-form: Fidenza worked example (public project)

Fidenza is project 78 on the second Art Blocks core above; it completed on 11 June 2021 ([Hobbs's account][Artist], [project page][Project]). `projectTokenInfo(78)` (selector `0x8c2c3622` + 64-hex argument), at both ends of the window below, returned words 2 and 3 = 999 and 999: 999 invocations of a 999 maximum. So this is a late secondary-market sample, not a mint study. Per the core's [source][Core], minting takes a recipient, project and attribution address; token ID = project × 1,000,000 + the pre-increment invocation; hash inputs include invocation and block context.

**Population.** Art Blocks GraphQL (`https://data.artblocks.io/v1/graphql`, [docs][Graph]), query `{tokens_metadata(where:{project_id:{_eq:"0xa7d8…d270-78"}},order_by:{token_id:asc},limit:100,offset:0){token_id features}}` at offsets 0 to 900 by 100 returned **999** rows: every ID 78000000–78000998 once, with all 11 fields; SHA-256 of the canonical JSON `633a341304cc31918bda958b77081815357a70b2213fcd6697a7a97f7c6c6941`. It is a dated platform snapshot (19 Dec 2026), no block parameter. Hobbs's illustrated scales match the returned labels for #65 Uniform, #944 Micro-Uniform, #545 Small, #206 Large, #329 Jumbo. With both uniform variants Uniform (189) exceeds Large (181).

**Paid resales in a window.** Blocks 26,000,000–26,599,999 (17 Sep–10 Dec 2026 UTC; headers: block 0x18cba80 time 1789681763, hash `0xaca0179f…9380e`; block 0x195e23f time 1796908127, hash `0x99961963…bcba`). 60 inclusive 10,000-block `eth_getLogs` tiles returned 7,308 core logs; keeping topic 3 in [78000000, 78001000) gave **70** unique (blockHash, logIndex) pairs, 40 distinct IDs, 67 transactions, zero mints. (A single 100,000-block request over 21,000,000–21,099,999 was refused with −32614, range limit 10,000. The Art Blocks single-token endpoint gave HTTP 429 while the paged GraphQL gave 999 rows.) Receipts matched Seaport 1.6 ([0x0000000000000068f116a894984e2db1123eb395](https://etherscan.io/address/0x0000000000000068f116a894984e2db1123eb395#code), 23,981 bytes, SHA-256 `ddb29888…fb71`) on 17 cases (11 one order, six two orders).

Acceptance tests: **D (direct-purchase proxy)**: transaction sender is the buyer; the seller offers one type-2 token with the transferred ID; recipient is the buyer; positive native consideration pays the seller; transaction value equals all native consideration including fees. **W (bid-side or wrapped payment)**: a type-1 wrapped-ether offer ([WETH 0xc02aaa39b223fe8d0a0e5c4f27ead9083c756cc2](https://etherscan.io/address/0xc02aaa39b223fe8d0a0e5c4f27ead9083c756cc2#code), 3,124 bytes) meets consideration delivering the ID to the buyer, with a matching WETH Transfer; the fulfilled ID does not recover the original bid criteria.

| Result | Figure |
|---|---|
| Detected paid resales / all project movements | 17/70 (24.29%), a venue-specific lower bound |
| Distinct moved IDs with a detected resale | 13/40 (32.50%) |
| Direct-purchase proxy | 13/70 (18.57%); 13/17 (76.47%) of detected resales; 13 events, 12 distinct works (one ID twice) |
| Bid-side or wrapped payments | 4/70 (5.71%), excluded from output lift |
| No qualifying Seaport match | 53/70 (75.71%) |

Replay index (block · invocation · test · amount; D amounts are gross ETH, W amounts net wrapped units to the seller; do not combine): 26006506·717·D·16; 26034928·905·D·18.65; 26035465·202·D·17.5; 26036717·448·D·34.48; 26037131·981·D·19.9; 26100235·613·D·22.5; 26150723·448·W·13.4325; 26151374·448·D·13.5; 26237769·656·W·15; 26239463·131·W·13.5; 26264712·131·D·17.69; 26437134·621·W·13.5603; 26535997·621·D·16.33; 26561457·489·D·15; 26569625·492·D·19.9; 26586658·335·D·16.75; 26587211·968·D·17.5. Using sales plus mints as the denominator would give 17/17 and hide unresolved movements; none of these fractions describes lifetime turnover. Buyer addresses were not profiled.

**Chosen against chance.** Let N = population, K = matches, n = distinct selected IDs, x = selected matches; p = K/N, q = x/n, expected E = n·p, lift = q/p, excess = x − E, gap = 100 (q − p) points; require x ≤ K, x ≤ n ≤ N, n − x ≤ N − K. K = 0 has no lift. With the 12 distinct direct-purchase works (448 counted once), Fidenza's trait mix against the 999:

| Field | Value | K of 999 | Base % | x of 12 | Lift × |
|---|---|---:|---:|---:|---:|
| Collision Check | No Overlap | 952 | 95.30 | 12 | 1.05 |
| Collision Check | Anything Goes | 30 | 3.00 | 0 | 0.00 |
| Collision Check | Relaxed | 17 | 1.70 | 0 | 0.00 |
| Colors | Luxe | 528 | 52.85 | 7 | 1.10 |
| Colors | Golf Socks | 111 | 11.11 | 3 | 2.25 |
| Colors | Rad | 86 | 8.61 | 2 | 1.94 |
| Colors | Politique | 64 | 6.41 | 0 | 0.00 |
| Colors | Baked | 47 | 4.70 | 0 | 0.00 |
| Colors | White Mono | 37 | 3.70 | 0 | 0.00 |
| Colors | AM | 30 | 3.00 | 0 | 0.00 |
| Colors | Black | 26 | 2.60 | 0 | 0.00 |
| Colors | Rose | 22 | 2.20 | 0 | 0.00 |
| Colors | Cool | 12 | 1.20 | 0 | 0.00 |
| Colors | Luxe-Derived | 11 | 1.10 | 0 | 0.00 |
| Colors | White on Cream | 10 | 1.00 | 0 | 0.00 |
| Colors | Party Time | 9 | 0.90 | 0 | 0.00 |
| Colors | Dark Lifestyle | 6 | 0.60 | 0 | 0.00 |
| Density | High | 605 | 60.56 | 6 | 0.83 |
| Density | Medium | 277 | 27.73 | 4 | 1.20 |
| Density | High AF | 68 | 6.81 | 0 | 0.00 |
| Density | Low | 49 | 4.90 | 2 | 3.40 |
| Have Margin | Yes | 572 | 57.26 | 8 | 1.16 |
| Have Margin | No | 427 | 42.74 | 4 | 0.78 |
| Outlined | No | 899 | 89.99 | 11 | 1.02 |
| Outlined | Yes | 100 | 10.01 | 1 | 0.83 |
| Scale | Jumbo | 512 | 51.25 | 6 | 0.98 |
| Scale | Uniform | 189 | 18.92 | 4 | 1.76 |
| Scale | Large | 181 | 18.12 | 2 | 0.92 |
| Scale | Micro-Uniform | 38 | 3.80 | 0 | 0.00 |
| Scale | Medium | 35 | 3.50 | 0 | 0.00 |
| Scale | Jumbo XL | 30 | 3.00 | 0 | 0.00 |
| Scale | Small | 14 | 1.40 | 0 | 0.00 |
| Shape Angles | Curved | 965 | 96.60 | 12 | 1.04 |
| Shape Angles | Sharp | 34 | 3.40 | 0 | 0.00 |
| Soft Shapes | No | 849 | 84.98 | 11 | 1.08 |
| Soft Shapes | Yes | 150 | 15.02 | 1 | 0.56 |
| Spiral | No | 964 | 96.50 | 12 | 1.04 |
| Spiral | Yes | 35 | 3.50 | 0 | 0.00 |
| Super Blocks | No | 758 | 75.88 | 9 | 0.99 |
| Super Blocks | Yes | 241 | 24.12 | 3 | 1.04 |
| Turbulence | Med | 427 | 42.74 | 6 | 1.17 |
| Turbulence | Low | 220 | 22.02 | 2 | 0.76 |
| Turbulence | High | 203 | 20.32 | 3 | 1.23 |
| Turbulence | None | 149 | 14.91 | 1 | 0.56 |

Reading, with the sample's weakness stated first: twelve works cannot show a preference. Uniform hits (#202, #335, #489, #981) are 4/12 versus 189/999, lift 1.76×, expected 12 × 189 / 999 = 2.27, excess 1.73, gap +14.41 points; one changed hit moves lift by 0.44; dropping one matching single-ID acquisition gives (3/11)/(189/999) = 1.44×. Golf Socks hits (#202, #717, #905); the joint Uniform / Golf Socks cell is 1/12 against 22/999, entirely driven by #202 (count joint cells, not correlated labels as independent votes). A zero hit is not avoidance. Full-run rates describe supply-relative purchase mix; to interpret preference, reconstruct the executable alternatives visible at commitment (price, timing, venue, basket) and report the sensitivity to removing the largest decision. No historical listing book or original bid criteria were checked, and a hypergeometric tail is defensible only under uniform distinct-ID sampling, unsupported for this market sample. No universal lift or recurrence threshold follows.

---

## 10. Movements and communities as dated, checkable clusters

Dated anchors, not a census or priority ranking. Work, release and exhibition dates differ from deployment dates. Process, organiser, reconstruction and circulation stay separate; collection-wide labels need release-wide evidence, otherwise classify the work.

**Observed first-code blocks** (bisection of `eth_getCode` on dRPC, assuming continuous deployment; the merge rechecked the code at the snapshot, not the search):

| Contract | First block with code | UTC | Bytes |
|---|---:|---|---:|
| [CryptoPunks market 0xb47e…BBB](https://etherscan.io/address/0xb47e3cd837ddf8e4c57f05d70ab865de6e193bbb#code) | 3,914,495 | 2017-06-22 19:40:00 | 6,969 |
| [Autoglyphs 0xd4e4…782](https://etherscan.io/address/0xd4e4078ca3495DE5B1d4dB434BEbc5a986197782#code) | 7,510,386 | 2019-04-05 21:13:34 | 6,638 |
| [SuperRare V2 0xb932…e0](https://etherscan.io/address/0xb932a70a57673d89f4acffbe830e8ed7f75fb9e0#code) | 8,486,734 | 2019-09-05 00:16:33 | 6,611 |
| [Art Blocks first core](https://etherscan.io/address/0x059EDD72Cd353dF5106D2B9cC5ab83a52287aC3a#code) | 11,338,811 | 2020-11-27 05:59:43 | 24,342 |
| [Nouns token](https://etherscan.io/address/0x9c8ff314c9bc7f6e59a9d9225fb22946427edc03#code) | 12,985,438 | 2021-08-08 16:02:23 | 17,520 |
| [The Memes (6529) 0x33FD…aF1](https://etherscan.io/address/0x33FD426905F149f8376e227d0C9D3340AaD17aF1#code) | 14,933,632 | 2022-06-09 16:49:12 | 807 |
| Checks Originals | 16,615,226 | 2023-02-12 21:00:35 | 24,474 |

(Code SHA-256 prefixes at the snapshot block 26,663,720: Punks 075710479c792e7a; Autoglyphs 3db0e2074e6f6d18; SuperRare c379aacb513b3671; Art Blocks b42bf52f57345634; Nouns 027b13f031d51c51; Memes cd329d7dd49b9589; Checks e7fc79acc2995220. The Memes' `name()` call reverted, so its label rests on official card and URI matches. SuperRare's first code in this table is September 2019, so it cannot establish launch-period works or a genesis roster.)

| Anchor date | What is supported | Boundary and source |
|---|---|---|
| June 2017 · CryptoPunks | early avatar lineage, pixel series, custom market | later pixel appearance does not prove age or lineage; [Nouns account of antecedents][s8] |
| 2 April 2018 · SuperRare launch | venue marker, inherited from the collector chronology | anniversary page returned HTTP 403 |
| April 2019 · Autoglyphs | ID-linked state and symbol schemes produce a character score; `draw(1)` (selector 0x3b304147) returned a `data:text/plain` string of punctuation and letter marks | `draw` checked, not a browser reconstruction ([source](https://sourcify.dev/server/v2/contract/1/0xd4e4078ca3495DE5B1d4dB434BEbc5a986197782?fields=all)) |
| 27 November 2020 · Chromie Squiggle | project 0 joins an authored script and mint-time seed to a deterministic series; `projectScriptByIndex(0,0)` is 5,519 bytes beginning `let numHashes = tokenData.hashes.length;` | no zero-artist-intervention claim ([release][s16], [mapping][s10], [workflow][s11]) |
| 8 August 2021 · Nouns | generated avatars, auction and treasury-governance context | an object can carry a community affiliation without its owner having voted; on-chain rendering is project-reported |
| 7 Aug 2018–4 Oct 2021 · Smoke and Mirrors | Aversano describes photographing sitters as tarot figures | production interval only ([artist][s13]) |
| 2021 execution · Three of Cups | artist deck and [2025 lot 4][s9] join a photograph, an Ethereum token and a physical scroll | shared-storefront contract; do not propagate photography to the contract; the token URI is an OpenSea metadata template that cannot authenticate the token alone |
| 22 October 2021 · Botto | first SuperRare mint; VQGAN + CLIP at first; voting feeds selection | preserve model period and human role; voting differs from buying a final work ([docs][s6]) |
| 2022 · Photographic Exploration #1 | [2024 lot 48][s17]: custom-trained Stable Diffusion model by Roope Rainisto, token 39 | model-based making supported; camera origin unknown |
| 9 June 2022 · The Memes #1 | 6529 card, season, ID, metadata URI match (`uri(1)` ends `…ytJAM`) | series membership is separate from visual technique ([card][s3]) |
| 3 Jan 2023 / 12 Feb 2023 · Checks | artist-described original open edition / elective migration to Originals | code boundary matches migration, not the initial edition ([project][s5]) |
| 19–26 April 2023 · Glitch: Beyond Binary | Sotheby's exhibition with Menkman's essay: a curatorial cluster | exhibition inclusion is not a process claim; require deliberate format, signal or decoding disruption ([exhibition][s4]) |
| 2023 · JPEG from A Vernacular of File Formats | artist describes a hidden message using DCT in a 2009–10 JPEG portrait; token 1 | keep the 2009–10 lineage beside the 2023 token date; no message recovery attempted ([lot][s15]) |
| Oct 2025 / Oct 2026 · Botto Studio | project dates a Studio launch, then room posts and chat | observing, commenting, voting and ownership are separate; do not project onto 2021 mints |
| 8 May 2026 · Keys and Gates | The Memes #493, photography programme (`uri(493)` ends `…jiFiI`) | choosing the invitation card does not prove choosing a photograph ([card][s12]) |
| 18 December 2026 · BUILD ON BELIEF | The Memes #589, season 17 (`uri(589)` ends `…9j0iY`) | one late member proves neither uninterrupted cadence nor full December coverage ([card][s19]) |

6529's [mission page][s14] supports decentralisation and reinterpretation, not every derivative; its "CC0 (public domain)" wording expresses intent, so retain the work-specific dedication, rights-holder, asset and version before reuse ([CC0 deed][s18] leaves other rights and endorsement separate). A specific remix claim needs a documented reference, motif or slogan and new context. For a future consented profile, compare distinct chosen works with a label against dated accessible alternatives with known labels; show denominators and missing exposure; collapse copies and matched migrations; a zero baseline leaves lift undefined. Ownership does not establish membership, voting, endorsement or a preferred style. These are proposed rules, not calibrated participation thresholds.

---

## 11. Holding and resale: reference figures for art against PFPs

**Bottom line: no calibrated holding or resale figure for art exists in these results. The pilot below is a small, biased sample, and it cannot establish an art-versus-PFP comparison.** One published context figure is given with its limits.

### 11.1 Pilot of current-holder age

Snapshot: block 26,663,721 (0x196db29), 2026-12-19T10:10:11Z (timestamp 1,797,675,011). Definition: current-holder days = snapshot time minus the latest observed incoming transfer, floored to days, events sorted by (block, log index); a final transfer to zero is not a current position. The "secondary-transfer proxy" means at least one event with a nonzero from and a nonzero to; it is **not a paid resale**, and it does not exclude self-transfers, escrow, wraps or shared control. It is transfer age, not beneficial-owner tenure. Quartiles are nearest-rank (the merge recomputed them from the listed days and they match; the histories themselves were not reproduced).

| Collection / role | Retrievable / attempted | Current positions | Holding days: min, Q1, median, Q3, max | Secondary-transfer proxy |
|---|---:|---:|---|---:|
| Chromie Squiggle (Art Blocks project 0) | 5 / 10 | 5 | 228, 1,417, 1,958, 1,966, 2,163 | 4 / 5 (80%) |
| Foundation shared ERC-721 art sample ([0x3b3e…5405](https://etherscan.io/address/0x3b3ee1931dc30c1957379fac9aba94d1c48a5405#code)) | 8 / 10 | 7 | 246, 1,640, 2,089, 2,124, 2,126 | 8 / 8 (100%) |
| Checks, Editions (open edition, [0x34eE…d6f9](https://etherscan.io/address/0x34eebee6942d8def3c125458d1a86e0a897fd6f9#code)) | 7 / 28 | 2 | 12, 12, 12, 12, 12 | 7 / 7 (100%) |
| Bored Ape Yacht Club (PFP comparator, [0xbc4c…f13d](https://etherscan.io/address/0xbc4ca0eda7647a8ab7c2061c2e118a18a936f13d#code), 16,790 bytes) | 7 / 10 | 7 | 59, 73, 502, 1,245, 1,915 | 7 / 7 (100%) |

Method: `GET https://eth.blockscout.com/api/v2/tokens/{contract}/instances/{token_id}/transfers`, fields block_number, log_index, timestamp, from.hash, to.hash, type; no key. Fixed systematic probes, not a probability sample: Squiggle IDs 0, 1111, 2222 … 9999; Foundation 2, 100, 200 … 900; BAYC 0, 1000 … 9000; Checks 1000, 2000 … 10000 then 100, 500, 1500 … 16000 (28 attempted; the result gives that second sequence only in abbreviated form, so the full list is not reproduced here). The endpoint has no as-of-block parameter; full pagination and exclusion of post-snapshot events were not documented. A later study must keep every page and filter `block_number <= snapshot`. Failures stay in the denominator.

| Collection | IDs with a usable current history → days | Returned but no current position | No usable response |
|---|---|---|---|
| Squiggle | 0→1966, 2222→1417, 4444→228, 6666→2163, 8888→1958 | none | 1111, 3333, 5555, 7777, 9999 |
| Foundation | 2→246, 200→1640, 300→2126, 500→1661, 600→2123, 700→2124, 800→2089 | 900 | 100, 400 |
| Checks | 9000→12, 11500→12 | 5000, 10000, 500, 4500, 15500 | 21 of 28 named IDs |
| BAYC | 2000→497, 3000→1245, 4000→73, 5000→1915, 6000→59, 8000→502, 9000→677 | none | 0, 1000, 7000 |

HTTP 500 failures make the retrievable set selection-biased. The two Checks positions (both 12 days) cannot calibrate holding; burned Editions are absent, so that row is conditional on survival. Foundation is a shared-platform sample whose edition status and creator were not checked per token; a genuine 1/1 cohort is missing. None of the four rows gives a verified paid-resale share, price, return or wash-trade exclusion. **Do not relabel 80% or 100% as resale rates.** The Foundation notice dated 27 April 2026 says assets and contracts persist after the front-end closes ([notice][FoundationNotice]); that is not proof of durable media.

### 11.2 The only published figure, and the measured resale share for one project

- **Published context:** the Art Basel / UBS [Art Market Report 2022, p.46][UBS] gives art-related NFTs in 2021 an average of **33 days between purchase and resale**, against 25–30 years in the conventional art market. The merge could not retrieve the PDF directly (HTTP 200 with an empty body); a search-indexed excerpt of the same PDF supported the wording. The underlying transactions were not audited, and one holding-figure source in the original investigation failed recheck without being identified. This is neither a taste cutoff nor a PFP benchmark.
- **Measured for one art project:** 17 of 70 Fidenza movements (24.29%) in 26,000,000–26,599,999 matched a specific Seaport paid-resale test (section 9). That is a lower bound for one venue and one 2026 window.
- Supply descriptions (10,000 Squiggles, 10,000 BAYC) do not make them the same collecting mode ([Snowfro][Snowfro], [BAYC description][BaycDescription]).

| Apparent disagreement | Resolution |
|---|---|
| The pilot found no paid-resale share, while the Fidenza test found one | the pilot's limit belongs to its four small samples; settlement events can sometimes be decoded without traces |
| Long current holding in the pilot versus 33-day completed resales in the report | different endpoints (open positions vs completed spells), populations, periods and selection; do not pool or claim art outlasts PFPs |
| Foundation sample as "1/1" | edition status unchecked; call it a shared-platform art sample |

To repair: pinned archival logs, retained responses, declared strata, entry/exit accounting and validated settlement adapters; separate open ages, completed sale spells, burns, gifts and custody; quantity-aware age bounds for 1155 lots (proposal, not measured).

---

## 12. Making: how a new piece is written in code

This part is mostly proposal. The recipes were **not implemented or cohort-tested**; precedents show process, not that a recipe works.

### 12.1 A reproducible container

Design proposal: a single UTF-8 HTML/JS file of at most 65,536 bytes, everything embedded, no runtime network. This is an assignment-style constraint, not an aesthetic threshold. Declare a 256-bit seed (64 lowercase hex characters in the URL fragment or a visible constant) parsed into eight unsigned 32-bit words; record generator version, integer PRNG, logical dimensions (for example 960×960), palette and explicit compositing; `render(seed, frame)` returns RGBA `ImageData` or an SVG string; motion uses integer frames 0..N−1; derive choices by domain separation (`seed|"palette"`, `seed|"layer:17"`). Keep time, locale, viewport, device-pixel ratio, unrecorded pointer or microphone state and network out of the saved work; embed and replay a bounded action log for interactive pieces. Integer geometry reduces variation, but antialiasing, fonts, GPU shaders and audio engines still need tests. This is not Art Blocks compatibility, whose [building guide][Build] requires resolution-independent behaviour and allows a registered dependency (tokenData.hash is the random source).

Corrections the merge made to the proposals: long-form means distinct outputs of one seeded generator, not N frames of one piece (a numbered-frame score is a separate temporal technique); an "xoshiro-style" generator needs full initialisation and state mapping specified; the audio-to-frame formula must be `frame = floor(sampleIndex / samplesPerFrame)` or `floor(sampleIndex × frameRate / sampleRate)`, not the multiplication form first proposed; equal RGBA buffers or SVG strings do not prove identical encoded images or synchronised audio; an asset-free simulation has no camera capture.

### 12.2 Techniques by scene (all proposals)

| Scene | Technique to write | What to test |
|---|---|---|
| Algorithmic | seeded grammar → ordered scene graph → raster; features from actual choices | variation should reveal the system ([overview][AB]) |
| Long-form series | one generator, separately recorded output seeds; recurring motif, variation schedule | review ordinary and weakest seeds, not just highlights; nothing here fixes supply or edition policy |
| Browser generative | inline canvas/SVG, seed parser, PRNG, render control, embedded font substitute | delivery context is not an aesthetic; no external imports |
| Flow field | integer value-noise angle grid, seeded starts, fixed-step streamlines, occupancy-based collision rejection, ribbon marks | direct density, spacing, flow; do not copy Fidenza's palettes, scales, rectangles or weights ([Hobbs, 2021-06-11][Artist]) |
| Pixel | original 16–128 cell grid, grammar or automaton, nearest-neighbour integer scaling, explicit alpha layers | the grid should shape form; Nouns' [run-length/SVG-rectangle approach][NounsProtocol] supplies no parts |
| Semantic text | original finite phrase bank and seeded grammar; embedded bitmap alphabet or paths | words carry the experience; no live corpus |
| Drawing score / ASCII | original symbols → marks, position, direction, order; show score and realisation | make the mapping legible; do not copy [LeWitt instructions][Lewitt] or the [Autoglyphs][s7] output |
| Participatory | seed plus a bounded action log `[{step,cell,tool,value}]`; export draft actions then replay | actions must matter; unrecorded clicks are not reproducible |
| Photography-related | label "simulated photogram": seeded analytic scene or distance field, projected light, deterministic grain | no camera, person or place claim ([Debevec's 1996 photogrammetry][Photo] uses real photographs) |
| AI-assisted | transparent authored rules or a tiny authored latent table; disclose actual model use | algorithmic unless a model run is evidenced |
| Audio | fixed-length PCM from integer oscillators, envelopes and seeded noise; embedded notation | playback timing does not certify identical files |
| Audiovisual | couple the score or sample index to offline frames with the corrected conversion | evaluate silence, transitions and relation of sound to image |
| 3D | original mesh grammar or distance field, fixed seeded camera, integer ray steps, software z-buffer | model and viewpoint serve the premise; avoid GPU variability where exact pixels matter |
| Illustration | authored contours, hatching, fills, subject grammar, line hierarchy | no tracing |
| Painting simulation | pigment grids, masked deposits, integer diffusion and evaporation, ordered translucent layers on a plan | Curtis et al. 1997 [watercolour paper][Watercolor] describes glazes; this is neither physical paint nor their implementation |
| Glitch | authored bytes and a named format; bounded seeded block permutation, bitplane shift or run splice; defensive decoding; before/after digests | a deliberate format intervention, not generic distress ([Menkman 2011][Glitch]) |
| Time-based | `state(seed, frame)`, fixed-point phase, frame rate, N, first/last frame, loop rule; still plus animation | poster frames cannot settle pacing |

**Writing precedents with a real mechanism:**

- *Long-form from chain:* Squiggle's script (5,519 bytes) reads `tokenData.hashes`; the generator contract builds the page with the p5 1.0.0 library embedded (230,431 bytes); the second project "I." by Ryley concatenates 24 script chunks into 422,292 bytes (SHA-256 `7708c225b9d4ef193daa71db10d9c33dc7ea6d530c68dc5cb7cc197c463dce66`; `projectScriptDetails(0)` = ("js@na", "", 24)), embeds a quantised conditional VAE–GAN as base64+gzip constants (weight groups of 278,528 / 18,464 / 867 bytes after decoding; both expected and actual lengths agreed), seeds its random streams from `tokenData.hash`, and has a separate branch for token ID "0" (check exceptions before treating the first output as typical). The script was read, not executed, and weights' history was not verified ([artist page][aiR], [repository][aiG]).
- *Process shown by a score:* Autoglyphs' `draw` returns a symbol grid that is both the data and the picture.
- *Rule-based generation with real audiences:* Terraforms' contract renders SVG with a live, clocked HTML variant (section 3), a reminder that what is visible depends on the renderer.

### 12.3 What makes code art strong rather than generic

Point to a visible relationship, trace it to a rule, and explain what that rule contributes. Complexity, rarity, saturation, polish, price and famous influences cannot do that work. Judge composition, palette, variety, unity, intent, technical finish, selection, taste fit and independence **separately**; a failure on one cannot be offset by another. For an uncurated generator review ordinary and weakest reachable combinations; for curation inspect the selection process and the selected work. A statement is a hypothesis; its absence leaves room for evidence in the work.

Sources and their weight: [Hobbs 2021-08-06][H] (consistency, variety and unity matter when outputs go straight to collectors; the earlier URL variant failed for one reader); [Hobbs on QQL, 2024-04-09][Q] and the [LACMA interview, 2024-06-05](https://unframed.lacma.org/2024/06/05/remembrance-things-future-conversation-tyler-hobbs-artist-experimenting-blockchain) (QQL candidates can be uneven; he dropped experiments that weakened the motif); the [Art Blocks curation board post, 2022-08-17](https://medium.com/the-link-art-blocks/meet-the-art-blocks-curation-board-696102e747e3) names aesthetics, conceptualisation, technical quality and innovation as separate criteria (visible excerpt only; no scoring formula); the [Art Blocks artist FAQ][rightsab] (expression, technical proficiency, conceptual depth, thumbnail capture timing; mutable guidance); [Getty formal analysis](https://www.getty.edu/education/teachers/building_lessons/formal_analysis.html) (line, form, space, colour, texture; no NFT benchmark). Two critique sources failed recheck without being identified; the merge reopened these pages and checked the narrow points above. The source base favours Ethereum generative art and Hobbs's account and cannot establish consensus for pixel, text, glitch, AI-assisted, audiovisual, participatory or physical work.

### 12.4 The critique checklist

1. **Establish the object.** Record script digest, dependencies and versions, assets, seed inputs, rendering environment, viewport, time model and input model. State whether the edition is uncurated, selected or interactive. Run unfamiliar art code in an isolated renderer.
2. **Freeze the review sample before viewing.** Record how seeds were generated and list them all, separate from artist-selected highlights; preserve failures; for a small finite set inspect all of it. A handpicked case proves possibility, not frequency. (Proposal: render all-zero and all-ff seeds and at least 100 fixed listed hex seeds at frames 0, N/2 and N−1, hash twice per tuple.)
3. **Inspect composition and palette twice**: contact sheet at consistent settings, then full-resolution outputs with annotated regions and rules. Whitespace is not wasted space, asymmetry is not imbalance, edge density is not depth of thought.
4. **Inspect the mechanism.** Map each expressive dimension to code and to contrasting outputs; do same-seed controlled changes; separate authored constraints, pseudo-random variation, external data and participant decisions; do not penalise purposeful repetition for low statistical diversity.
5. **Inspect finish in the intended medium.** Stills: settled output and export. Animation: the inspected interval and frame settings, start-up, transitions, loop seam. Interaction: actions and resulting states. Plotted or material output: a screen render cannot establish finish.
6. **Write a reasoned judgement** per dimension as supported / concern / unknown / not applicable, recording `dimension / judgement / script location / seed or state / output region or time / observable reason / contrary evidence / revision / uncertainty`. Technical failure is kept apart from aesthetic disagreement; do not total into a beauty score.
- Questions: composition (occupied and empty regions, scale, rhythm, trace placement to code, a working seed and a counterexample); palette (ground, dominant groups, accents, proportions, interaction with density; monochrome and deliberate clashes are legitimate); range and unity (hold palette fixed, compare geometry and mark behaviour, then vary palette; find pairs with different metadata but nearly identical experiences and the reverse); intent and subtraction (disable the mechanism; remove an interesting layer if it hides the main action); finish (replay saved inputs, resize, missing assets, incomplete frames).
- Static warnings (not measurements): `fetch(`, `XMLHttpRequest`, `WebSocket`, `import(`, `Date`, `Math.random`, external http assets, unintended data media; string rejection is coarse, so also execute in network-disabled isolation. Unchanged tutorial logic presented as novel, highlights alone, cosmetic variation sold as range, dead controls and broken branches hidden by thumbnails are warnings to investigate.
- Seed counts, middle-frame conventions and similar choices are proposals, not calibrated numbers. No universal palette size, entropy band, good or bad seed rate, sample size, novelty distance, safe percentage of change or minimum count of changed features was found.

---

## 13. Where matching a taste ends and copying begins

### 13.1 The boundary

Match **high-level process and relationships**, never recognisable expression. Do not start from token images, trait sheets, recovered scripts, SVG paths, run-length parts, prompts, audio, logos, silhouettes, distinctive compositions, source palettes or weights, or frame-for-frame sequences. Invent subject, geometry, spatial grammar, words, sound, byte sources and titles. Keep artist names, project names, likenesses, signature motifs, source images, seeds and project code out of generation (prompts, negative prompts, filenames, comments, tags, conditioning images, adapters, presets); keep real credits in the research register only. A disguised verbal recipe for a signature look fails even without a name. A palette swap that leaves the source composition intact fails. This extends the [PFP copy boundary][P] to spatial relations, time, interaction and series. **The investigators found no quantitative copyright-safe similarity threshold, no safe shared-pixel or trait percentage, and no automatic permission from owning a token.**

### 13.2 What a measurement showed about whole-image and interior comparisons

A retrieval-only diagnostic used the 20 × 24 pixel inline previews in the artist's article [Artist Ownership of Works][rightshob] (sum of absolute RGB differences, smaller = closer; hflip / vflip / both = the second image reflected before comparison):

| Pair | As shown | Horizontal | Vertical | Both |
|---|---:|---:|---:|---:|
| Fidenza #420 vs repeated #420 | 0 | 44846 | 46398 | 45458 |
| Fidenza #42 vs Flipped Fidenza #42 | 33563 | 3523 | 33525 | 30153 |
| Fidenza #420 vs #42 (same series) | 55346 | 53166 | 56014 | 53866 |
| Fidenza #198 vs Fidenza Rock #198 | 52674 | 62450 | 67528 | 67526 |

The flip becomes conspicuous only after alignment (3,523 vs 33,563). The rock piece scored about as far from #198 as two unrelated outputs (52,674 against 55,346) even though the artist identifies central reuse. At CDN width the rock's coloured bands still converge through the middle while the contour and ground changed. Lesson: **a global pixel comparison can miss a reused interior; inspect crops, mirrored and rotated alignments, edges, silhouette, negative space and local junctions too.** These are page previews, not token masters; no error rates or calibrated cutoff follow.

### 13.3 Independence review (proposed)

1. Search the handoff for creator aliases, titles and direct references and remove them.
2. Require a positive design reason: for a brief such as "sparse field, occasional dense detail, repeatable from a seed", a possible original answer is sound travelling between newly generated rooms, wall thickness absorbing pulses, only coincident echoes leaving a mark. Ask the maker to show how changing absorption alters empty space and how changing the room network alters rhythm; save sketches, revisions, dependencies, seed list and explanation.
3. Compare source and behaviour: with lawful access, compare asset hashes and code after stripping formatting and renaming locals; look at unusual constants, lookup tables, branch order, geometry construction and the order of random draws; distinguish library boilerplate from distinctive logic. Do not pass reference snippets back to the maker.
4. Compare blind: hide titles, describe the candidate alone and record spontaneous attribution; render variant seeds including extremes under fixed viewport, renderer, colour space, background and timestamps; compare each against the register at native scale and as aspect-preserving previews; check equal hashes; review the nearest pairs on a contact sheet.
5. Review time and range: complete loop cycles, transitions, phase shifts, reversals, sound cues; replay identical input traces including idle and reset; compare how motifs vary together across seeds. A single benign still cannot clear a generator.
6. Decide and record `candidate version / reviewer and date / approved taste evidence / comparison IDs and omissions / renders and transforms / closest pairs and local findings / process differences / rights decision / originality decision / changes and rerun`. Fail on borrowed project code or motif, recognisable restaging, distinctive repeated choreography, or credible imitation of a living artist's signature combination, and on titles or branding implying participation or endorsement. If imitation is the selling point, stop: that needs a separately consented collaboration. A credit or permissive licence cannot cure it. A pass applies to the reviewed scope only.

For learned work also exclude reference-image conditioning on collected works and weights trained to imitate an artist; log inaccessible training material as residual uncertainty in light of [memorisation research][aiM] (Carlini et al., 30 Jan 2023: training examples can be recovered from diffusion models).

### 13.4 Rights and originality are separate questions

Rights ask what a use permits; originality asks whether the result could substitute for a particular artist's work. Neither purchase nor wallet consent permits adaptation. No legal clearance is given here; US readings only.

| Source | Reading | Limit |
|---|---|---|
| [17 USC §§102, 106, 107][rightslaw] and [Copyright Office FAQ][rightsfaq] | a procedure or system as such is outside copyright; original expression can be protected; fair use weighs purpose, nature, amount and market effect | a fresh implementation can still reproduce a composition |
| [US Copyright Office, Digital Replicas report, July 2024, §III pp. 53–54][rightsco] | style in isolation is distinguished from a particular work; concerns about displacement at scale | similar output still needs review |
| [Hobbs, Artist Ownership of Works][rightshob] | a flip, art inserted into a rock, and "more independent" algorithms, shapes and colours; centrality of borrowed material as a critique question | his fair-use views are his own |
| Art Blocks licences ([staging guide][rightsstage], [FAQ][rightsab]) | licence options are NFT License, Creative Commons or custom; FAQ describes display of the collector's token and rejects mass reproduction under the standard licence | legacy menu; seek the exact grant |
| Art Blocks V3 [source][rightssrc2] | the licence field is editable while a project is unlocked (setter at lines 1036–1044, reader 1387–1410, scripts from 1537); the core's LGPL header does not grant rights over artwork | archived source; deployed-code equivalence not claimed |
| Chromie Squiggle, 27 Nov 2020 ([record][rightssquig]) | licence field "NFT License", chain_id 1, link null | version unresolved; do not import a revenue cap silently |
| Neophyte MMXXII, 22 Mar 2022 ([record][rightsneo]) | "NFT License 2.0" | check for extra conditions |
| Fidenza, 11 Jun 2021 ([record][rightsfid]) | "CC BY-NC 4.0" | applies to the label only, not scripts or fonts by inference |
| [NFT License v2.0][rightsnft] (revised 5 Nov 2018), §§2–5 | personal use, specified displays, own merchandise using the purchased art with a **$100,000 annual gross revenue** cap; modification (including colour changes) needs prior written consent subject to the extension carve-out; rights end on disposal | no blanket right to generate a new series |
| [CC BY-NC 4.0 deed][rightsccnc] | sharing and adaptation for noncommercial purposes with credit, licence link, change notice; no added restrictions | a paid mint or sales promotion is outside this route pending clearance (editorial policy) |
| [6529 licence, 23 Feb 2023][rightsml]; [Memes #16, 20 Sep 2022][rightsmeme] (ERC-1155, CC0 in structured data; [OpenSea][rightsos] lists Ethereum) | CC0 announced for The Memes and Meme Lab, with Gradients distinguished | retain the work-specific dedication |
| [CC0 1.0][rightscc] | permits copying, modification, commercial use; patent, trademark, privacy and publicity rights remain; avoid implied endorsement | retain research credit as policy |
| [SuperRare terms, effective 28 Oct 2026, VI.A–D, VII.F][rightsterms] | default licence gives the lawful owner limited noncommercial rights, ended on transfer; modification and derivatives need creator consent; a different grant clearly referenced in metadata at mint is allowed, replaceable only by public authenticated action | no particular sale cleared |
| [SuperRare copyright guidelines, 21 Feb 2025][rightssr] | copyright is distinct from purchase absent written conveyance | its "display-only" shorthand omits the personal copies allowed by VI.B |

For every asset (output, generator, library, font, sound, dataset, model, listing) log origin, author, licence and version, allowed acts, commercial scope, attribution, transfer conditions and conflicts; check viewing, local analysis, redistribution and mint separately; exclude inputs with unresolved rights. Current page fields cannot establish earlier grants, revocation effects, separate agreements or every contributor's authority. Other jurisdictions, moral rights, passing off and publicity were not examined.

---

## 14. From profile to brief

### 14.1 The private record and the decision test

Keep a private record per proposed constraint: contract, project, token, decision occasion and chooser, payment or claim evidence, reveal and availability at commitment, dates, media version and digest, process source, alternatives, exclusions, counterexamples, status. Separate what is known now from what was visible then. Keep a decision ledger and a distinct-design ledger; collapse proven wrappers and repeated images for visual evidence; keep display, holding, governance and purchase apart. The holder reviews abstractions before wider disclosure.

| Evidence at commitment | Inference allowed |
|---|---|
| Gift, unexplained receipt, or redemption alone | none, positive or negative |
| Voluntary blind participation | the project and its disclosed system; realised outputs stay open |
| Restricted bid | only the requested predicate |
| Revealed primary or selected resale | visible relationships against comparable available works; an isolated winning bid says little about rejected alternatives |
| Documented seed search | attribute to the actual curator; compare with the viewed candidates if recoverable |
| DAO winner bought at auction | compare what reached the buyer; keep prior votes and rejected candidates out of the buyer's menu ([Botto][aiB]) |

**Test a relation before assigning a knob.** Freeze a predicate and its inspection method before scoring: "the highest-chroma region is an isolated accent surrounded by quieter ground" needs a segmentation rule or recorded human judgment. For the same eligible distinct designs with known labels, N = universe, K = matches, n = selected, x = selected matches; report x/n beside K/N, expected nK/N and lift (x/n)/(K/N) where defined. If the denominator is absent or the feature never varies, leave the control free. Check that the direction survives dropping a dominant project or occasion, collapsing repeats, and assigning unknowns in opposing directions. Repeat within artist, holding venue, period and price comparable. An all-AI menu cannot show a preference for AI; a training corpus is never the buyer's opportunity set. Ratios with zero denominators are undefined. Promote a relation only on explicit holder endorsement or stable convergent evidence from independent choices against credible alternatives; there is **no numeric promotion threshold**. A supply comparison alone earns a "comparison draft". For the evidence sentence use: "Of [distinct chosen works with usable previews] from [eligible decisions and date range], [count] showed [measured property at stated scale], compared with [count and denominator of visible eligible alternatives]." Without a comparison set, say so and report descriptive shares only.

### 14.2 Translate observation to code controls

Save crop, decoded colour space, alpha and ground handling, scale, quantisation and frame selection (the collector's schema is a measurement contract). Palette: compare area shares by visual role. Edges: edge pixels ÷ valid pixels with the same Canny settings; grayscale entropy with fixed bins as a separate observation; closely spaced lines are not filled mass. A proposed starting target for continuous traits is the median across distinct selected designs in the supported branch, with spread and exceptions; summarise time-based works per work so a long clip does not outvote a still; keep branches separate if a median describes neither; never map lift to saturation, mark count or speed.

| Observation | Control to try | Guard |
|---|---|---|
| ground, subordinate field, accent | relative lightness, chroma, area, placement; geometry or exposure separately from hue; invent new hues | a palette table is not a brief |
| busy boundaries around a quiet field | spacing, stroke width, subdivision depth or rest duration | fine lines are not solid mass |
| recurring period or scene | a documented grid, format, dependency budget or interaction constraint | do not date by colour; a gallery listing does not establish process |

### 14.3 From supply mode to design

| Mode | Design |
|---|---|
| Unique work | a composed endpoint; the artist selects and refines a state; keep score and revision history |
| Fixed edition | one stable master with repeatable playback; if variants exist, record what varies and who chose it |
| Open edition | a shared performance or identical replay; do not infer demand for repetition from supply rules |
| Uncurated long-form | an output family; stabilise the weakest reachable combinations before release; a blind participant supplies no evidence for realised palette |
| Curated long-form | a search surface; save the chosen state and generator version ([QQL][Q]) |

Operation matches: algorithmic drawing (a local movement rule integrated until a reserved void or another path; vary curvature, separation, stopping condition); pixel/text (cell grammar or parser for new instructions); photography or painted surface (an authorised new exposure or original marks, masks from light or pressure, controlled passes; if capture is essential and unavailable, mark the process unmatched); modelled space (geometry, illumination, occlusion, camera path); glitch (interrupt a self-authored signal at a chosen stage; bypassing the interruption should remove the fault); model-based (specify authorised corpus, model, conditioning, selection and playback; compare live and captured behaviour); sound, animation or participation (couple an envelope, simulated event or consented gesture to a state change with attack, persistence, decay, silence, reset).

Public precedents for process-aware pieces (catalogue readings only, no live update or hardware test): [Ian Cheng, 3FACE, Verse, 25 Aug 2022][V] (an update action as the wallet changes: separate a stable rule from an explicitly refreshed accent; avoid diagnosis, enable offline replay); [Refik Anadol, Unsupervised – Data Universe – MoMA, Feral File, 2021][D] (Ethereum, silent looping video from an archive-based simulated latent walk: define what proximity means before drawing); [Anadol, Unsupervised – Machine Hallucinations – MoMA, Feral File, 2021][M] (generative software with sound, StyleGAN2 with ADA; the live work is too demanding for ordinary playback and a capture is supplied: specify the runtime and test the actual deliverable).

### 14.4 A worked, hypothetical brief (no wallet data)

*Borrowed Silence.* Suppose the holder endorses algorithmic drawing and repeated visible choices support a large quiet ground, locally dense boundaries and a brief warm accent, while an apparent affinity for a release era comes entirely from blind participation.

> Write a drawing that makes a gap feel borrowed. Give each growing patch a boundary that stops when it meets a neighbour. When a patch stops, transfer its unused drawing time to a nonadjacent patch. Keep the central breathing space intact. Show the transfer as a momentary warm stain at the receiving edge. Let it fade into a cool ground. The viewer should be able to follow a handoff without a legend. Store a replayable score. Let the seed change where growth begins and the order in which neighbours meet; keep the transfer rule, quiet interior and accent role fixed. Tune minimum separation for open area, local branching for busy edges, stroke width for occupied mass, fade time for accent exposure. Choose hues and boundary geometry afresh. Deliver a local browser work with a saved initial state, versioned dependencies and a labelled capture.

Weaker evidence changes the code: if the evidence supports stills only, offer a static drawing where transferred time becomes extra boundary detail; if the warm accent was a blind outcome, release the hue constraint; if a valued fixed grid is documented, quantise growth to it. Acceptance: with the seed fixed and the transfer disabled, rhythm and detail distribution should visibly change (otherwise revise the mechanism); with the rule fixed and the palette swapped the composition should keep its identity; inspect sparse and crowded states; show the holder unlabelled alternatives and log disagreement as new testimony. A second worked example from the same record: a seeded score of pauses and strokes with invariant width and varied spacing and topology (an original mapping, not a Fidenza reimplementation). A Fidenza-based worked rule from section 9 (constant-width marks) is a **proposed** brief translation, not a conclusion about those buyers.

---

## 15. The AI art question

AI is a process hypothesis; describe the visible work separately (broad margins, broken contours, hard light, a slow return to the opening frame). Document corpus → model or rules → conditioning → selection → edits → delivery, including who acted and where inference ran. Similar looks across learned and procedural works weaken an AI-specific reading; different looks with the same disclosed procedure invite one. A taste for sequencing, voting or learned variation calls for different code. The earliest linked AI example here is from 2018; no 2017 anchor, priority or continuity claim follows.

| Work or source | What it supports | Evidence |
|---|---|---|
| [Barrat, AI Generated Nude Portrait #7 Frame #190][aiH], 2018 (Christie's Art + Tech Summit; 25 Jul 2023 sale record concerns a physical card) | card holders could claim a frame; a gift or redemption is weak evidence of choosing the pictured frame | lot and [metadata][aiY] read |
| [SuperRare legacy contract][aiS], token 380 | metadata names the title, Robbie Barrat, year 2018, a GAN trained on oil paintings of nudes | RPC, verified source, metadata GET |
| [Botto / SuperRare][aiB], Oct 2021 | first DAO vote 8 Oct, first mint 22 Oct; VQGAN + CLIP at first, diffusion later; a weekly buyer chooses from what survived collective selection | project account only; owning an output does not mean voting |
| [Claire Silver, Genesis][aiV] (BrainDrops, 15 Nov 2021) | raw AI images arranged to tell a story; sequencing is a creative operation | series page; no model or endorsement inference |
| [BrainDrops contract][aiE] | project 3 "Genesis" has an empty artist string; the credit comes from the series, not the contract | RPC, source |
| [Botto engine][aiD], 7 Jan and 8 Jul 2025 | period 9 added image-to-image remixing; period 11 added creative reasoning; date the method apart from the mint | documentation read |
| [Ryley, I.][aiR] ([Art Blocks Studio][aiA], 6 Mar 2025) | synthetic eyes as training material, expression as variable, a compact conditional VAE–GAN as the medium; the artist reports coding help from language models | artist, platform, RPC (section 12.2) |
| [Botto Studio][aiB], Oct 2025 / Oct 2026 | public sessions, later room posts and chats | separate observing, commenting, voting, buying |

Botto's published denominators (a starting voting pool of 512 and a weekly replacement of 350, per the [engine documentation][aiD]) are not independently measured and not constant across periods; the contract holding each winner is unresolved. Research context: [Hobbs in Right Click Save, 24 Oct 2022][aiQ] (choosing favourites before Art Blocks; pressure when every output goes to a collector: test the weakest seed); [ControlNet, Zhang et al., 10 Feb 2023][aiP] (spatial controls such as edges, depth and segmentation: an original geometry can constrain synthesis); [Carlini et al., 30 Jan 2023][aiM]; [Wadinambiarachchi et al., 17 Mar 2024][aiW] (in visual ideation with an initial example, AI assistance increased fixation and gave fewer, less varied and less original ideas: sketch independent alternatives before viewing samples); [Ted Chiang, 31 Aug 2024][aiN] (art lies in decisions at small as well as large scales: ask who specified the edges, interruptions and transitions). These measure no NFT preferences and certify no originality.

**Practical rule.** A model can be part of the code. Where learning matters, train on a new documented corpus and package decoder, weights and seeded renderer; if weights are excluded, describe a procedural analogy and name the missing step; use a general model only if a deliberate constraint visibly matters against a simpler version. An external generation call followed by playback is a precomputed work: say where inference happened.

**Worked alternatives (hypothetical, no wallet data).** Chosen works favour pale fields, dark branching marks and uncertain boundaries; independent evidence favours learned transitions. Brief: "a tide chart whose channels appear to remember a vanished coastline" with no source artwork as input.
- *Learned generator:* write a sediment simulation, save original paired fields and tide phases, hold out entire terrain seeds, train a conditional autoencoder with a narrow latent space, freeze and package the decoder, derive endpoints from a seed, interpolate along a closed path, draw contours from the decoded field; record preprocessing, split, weight digest, runtime, seed, loop phase; keep it only if its errors make meaningful new connections while the empty shore stays legible.
- *Rules only:* advect and erode a seeded height field, store prior channels as a decaying mask, trace level sets, vary tidal forcing over a cycle and check the seam; preserves emergence but not learning from a corpus.
- *Authored sequence:* a contact sheet, chosen states for arrival, breach and retreat, a small fork carried across cuts; shuffle the order, and if the meaning survives unchanged, revise; label as curated.
- *Feedback:* consenting reviewers choose among anonymous variations; log parent seeds and decisions; shift the next sampling distribution; compare with a run that ignores votes; an automated scoring loop is a simulation and implies no DAO endorsement.
- *Pretrained diffusion with control:* original topographic contours as conditioning; fixed model, sampler, prompt and noise seed; save checkpoint and control versions, input rights, masks, prompts, steps, guidance, sampler settings, rejected sheets and edits.
Hide titles and provenance, ask a reviewer to find the recurring rule and what varies, and compare the procedural baseline, unrestricted generation and controlled output; drop a model whose texture could accompany any subject. No preference test was run.

**Audit trail for the AI examples** (block 0x196db30, timestamp 1797675095, 19 Dec 2026 10:11:35 UTC, hash `0x6b1f40f810abdd26efe17cd3685b2c2d90c43e666271a389b138e0fdacd5bfbb`; finality untested; the endpoint was not named in the result). Code lengths and SHA-256: [0x41a322b28d0ff354040e2cbc676f0320d8c8850d](https://etherscan.io/address/0x41a322b28d0ff354040e2cbc676f0320d8c8850d) 6,493 bytes `7fa8c1c0…f765`; [0xdfde78d2baec499fe18f2be74b6c287eed9511d7](https://etherscan.io/address/0xdfde78d2baec499fe18f2be74b6c287eed9511d7) 24,575 bytes `0c66a6b3…0001`; [0x000000a35301fa5784e820f489003ffcffdc69a6](https://etherscan.io/address/0x000000a35301fa5784e820f489003ffcffdc69a6) 45 bytes `0f707bbd…d325`; [0x00000000559ca3f3f1279c0ec121c302ed010457](https://etherscan.io/address/0x00000000559ca3f3f1279c0ec121c302ed010457) 21,654 bytes `1d27062c…38f6`. The 45-byte proxy returned `0x363d3d373d3d3d363d7300000000559ca3f3f1279c0ec121c302ed0104575af43d82803e903d91602b57fd5bf3`, whose bytes [10,30) are the implementation address. Calls (eth_call, selector then padded arguments): `tokenURI(380)` 0xc87b56dd; `tokenIdToProjectId(3000308)` 0x1b689c0b → 3; `projectDetails` 0x8dd91a56; `tokenURI(3000308)` → `ipfs://QmTYtF6Yr9W1mKSs3bsEEdz8EGbaCRqNCkb48aimUyACF3/3000308` (a getter that concatenates a base and the ID, so a URI string alone proves little); `projectScriptDetails(0)` 0xeb9cd5d4; `projectScriptByIndex(0,j)` 0x8c3c9cdd for j = 0…23. A gateway fetch at the BrainDrops CID returned a migration notice, so token-file confirmation of model, edits and attribution stays open. Model training history, corpus permissions and pixel fidelity were not verified.

---

## 16. What nobody could verify

- **Whole-wallet history.** The ledger route was tested on two public institutional wallets only. No private wallet, no whole-history recall measurement, no live Batch or range event validation, no 10,000-receipt benchmark. Unknown emitters, custom events, constructor assignments, missing archive ranges and custody remain material. Historical listing books, original bid criteria, shown previews, buyer attention and independent decision counts were not recovered, so no choice rate or mint probability follows.
- **Media and rendering.** The 54-token sample is a convenience sample. No authenticated original download, no complete offline replay, no historical storefront capture, no audit of renderer upgrade history, no cross-browser, GPU, DPR or aspect-ratio verification, no live validation of Terraforms #2, no video token with variable rate, disposal-sensitive GIF, HDR or audio sync. The cause of the Terraforms #1 URI change is unknown. SuperRare 4437's persistence is unknown. The Nifty Gateway closure date and one media page failed recheck.
- **Visual measurement.** Two Art Blocks stills cohorts, one platform, mostly 2020–2022; no photography, AI, pixel PFP, 1/1 painting, Manifold or Transient Labs works; no human taste labels; no inter-reader agreement; no adjective thresholds or quality metric; the second cohort's sample counts conflict (94 vs 88) and the source for the colourfulness anchors failed recheck. The metrics describe, they do not predict taste.
- **Attribution.** No verified token-level creator for a Manifold creator instance, a Transient Labs clone or a shared contract (OpenSea Shared Storefront, Rarible, Zora, Highlight); no member-to-wallet mapping for any collective; no wallet linked to Snowfro, Tyler Hobbs or XCOPY under the strict rule. The seven source rechecks that failed on this subject were not individually identified. Platform lead tables in section 6.3 are leads only.
- **Collecting modes.** The original Checks sale's historical numerical cap, any finalisation transaction, individual burns joined to successor tokens, a verified limited-edition deployment, curated-box manifest, subscription ledger, Manifold instance, a long-form seed transaction, HUMAN ONE's chain deployment and chip, and any physical fulfilment were not verified.
- **Movements.** Dated anchors, not a census; no priority claim; no complete SuperRare genesis roster; no continuous Memes cadence; no measured participation; Botto accounts are period-specific; first-code blocks assume continuous deployment.
- **Holding and resale.** No calibrated holding or resale figure for art or for PFPs. The pilot had 5/10, 8/10, 7/28 and 7/10 retrievable histories, undocumented pagination and block filtering, and unverified Foundation edition status. The UBS figure was confirmed only through an indexed excerpt, and one holding-related source failed recheck without being identified.
- **Making.** Recipes and the 65,536-byte container are proposals; nothing was implemented, rendered or cohort-tested; no demonstrated artistic sufficiency of that budget. No numeric thresholds for novelty, seed quality, sample size or safe change. The critique rubric was not applied to any script, and no current renderability of Archetype, Fidenza or QQL was tested.
- **Rights and copying.** No quantitative copyright-safe similarity threshold; no automatic permission from token ownership; the licence fields read are current page fields; the diagnostic comparison used 20 × 24 page previews and gives no error rates; only US sources; no clearance of any real use.
- **Time.** Every result ends at its recorded block on or before 19 December 2026; the rest of December is unobserved. Two investigations used the tip block without testing finality.
- **Source integrity.** The following reported failed source rechecks but did not say which page: one on the media route, seven on creator attribution, four on the visual-words literature, one on holding figures, two on critique sources. Statements resting on them are marked provisional here, and none was repaired with a guess.

---

## Sources

[C]: https://api.imd.fun/artifacts/45d175386d55ac6eb21e93a1ab3ab970885f71f0c83e2b40b35a9b11fed45f50
[P]: https://api.imd.fun/artifacts/3b2a2476532272ca5005f3c9ba7e793a997efe80949a16cdf75c7c243c12c78b
[F]: https://github.com/Identity-md/research/blob/b26305dd1dfbf89a90118812f09fdbabb73a8c6e/jobs/d6e3aaf9-b4e8-49c1-9722-aa74c6e1a8a2/files/artifacts/goal/writeup/report.md
[lN]: https://nouns.center/dev/nouns-protocol
[lE]: https://docs.ens.domains/dao/proposals/7.14/
[lB]: https://docs.blockscout.com/devs/apis
[lM]: https://docs.mevblocker.io/reference/api/transaction-endpoints
[lrpc]: https://ethereum.org/en/developers/docs/apis/json-rpc/
[l721]: https://eips.ethereum.org/EIPS/eip-721
[l20]: https://eips.ethereum.org/EIPS/eip-20
[l1155]: https://eips.ethereum.org/EIPS/eip-1155
[l2309]: https://eips.ethereum.org/EIPS/eip-2309
[ltr]: https://www.quicknode.com/docs/ethereum/trace_transaction
[lS]: https://docs.opensea.io/docs/seaport-events-and-errors
[lI]: https://raw.githubusercontent.com/ProjectOpenSea/seaport-types/main/src/lib/ConsiderationEnums.sol
[lO]: https://docs.opensea.io/docs/seaport-models
[lnounsToken]: https://raw.githubusercontent.com/nounsDAO/nouns-monorepo/master/packages/nouns-contracts/contracts/NounsToken.sol
[lbase721]: https://raw.githubusercontent.com/nounsDAO/nouns-monorepo/master/packages/nouns-contracts/contracts/base/ERC721.sol
[m5]: https://eips.ethereum.org/EIPS/eip-4906
[m6]: https://docs.ipfs.tech/how-to/best-practices-for-nft-data/
[m7]: https://docs.ipfs.tech/concepts/ipfs-gateway/
[m8]: https://www.rfc-editor.org/rfc/rfc2397.txt
[m10]: https://docs.opensea.io/docs/media-and-traits
[m13]: https://sourcify.dev/server/v2/contract/1/0x059edd72cd353df5106d2b9cc5ab83a52287ac3a?fields=sources,abi
[m14]: https://sourcify.dev/server/v2/contract/1/0x73da73ef3a6982109c4d5bdb0db9dd3e3783f313?fields=abi
[rab]: https://docs.artblocks.io/protocol/on-chain-storage/
[rff]: https://ffmpeg.org/ffprobe-all.html
[rvideo]: https://ffmpeg.org/ffmpeg.html
[vH]: https://infoscience.epfl.ch/entities/publication/e64ec735-2e1b-45ea-bc83-71f6d735068e
[s2]: https://eips.ethereum.org/EIPS/eip-5791
[s3]: https://6529.io/the-memes/1
[s4]: https://www.sothebys.com/en/digital-catalogues/glitch-beyond-binary
[s5]: https://checks.art/
[s6]: https://docs.botto.com/
[s7]: https://sourcify.dev/server/v2/contract/1/0xd4e4078ca3495DE5B1d4dB434BEbc5a986197782?fields=all
[s8]: https://raw.githubusercontent.com/nounsDAO/nouns-monorepo/master/packages/nouns-contracts/README.md
[s9]: https://www.sothebys.com/en/buy/auction/2025/digital-art-day-auction-2/three-of-cups
[s10]: https://raw.githubusercontent.com/ourzora/zora-drops-contracts/main/src/ERC721Drop.sol
[s11]: https://raw.githubusercontent.com/manifoldxyz/creator-core-extensions-solidity/main/packages/manifold/contracts/burnredeem/BurnRedeemCore.sol
[s12]: https://6529.io/the-memes/493
[s13]: https://www.justinaversano.com/smokeandmirrors
[s14]: https://6529.io/about/the-memes
[s15]: https://www.sothebys.com/en/buy/auction/2023/glitch-beyond-binary/jpeg-from-a-vernacular-of-file-formats-2009-2010
[s16]: https://www.artblocks.io/collection/chromie-squiggle-by-snowfro
[s17]: https://www.sothebys.com/en/buy/auction/2024/digital-art-day-sale-2/photographic-exploration-1
[s18]: https://creativecommons.org/publicdomain/zero/1.0/
[s19]: https://6529.io/the-memes/589
[Artist]: https://www.tylerxhobbs.com/words/fidenza
[Project]: https://www.artblocks.io/collection/fidenza-by-tyler-hobbs
[Core]: https://sourcify.dev/server/v2/contract/1/0xa7d8d9ef8d8ce8992df33d8b8cf4aebabd5bd270?fields=sources
[Graph]: https://docs.artblocks.io/developer/graphql/
[AB]: https://docs.artblocks.io/protocol/overview/
[Build]: https://docs.artblocks.io/creator-onboarding/artists/1-building-your-project/
[UBS]: https://www.ubs.com/global/en/our-firm/art/art-market-insights/download-report-2022/_jcr_content/root/contentarea/mainpar/toplevelgrid/col_2/tile.0053835476.file/bGluay9wYXRoPS9jb250ZW50L2RhbS9hc3NldHMvY2MvYWJvdXQtdWJzL2NvbnRlbXBvcmFyeS1hcnQvcGRmL3RoZS1hcnQtbWFya2V0LTIwMjIucGRm/the-art-market-2022.pdf#page=46
[FoundationNotice]: https://www.foundation.app/?tab=Creators
[Snowfro]: https://www.snowfro.com/projects/chromie-squiggle
[BaycDescription]: https://ethereum.org/apps/bored-ape-yacht-club/
[NounsProtocol]: https://nouns.center/dev/nouns-protocol
[Lewitt]: https://whitney.org/education/families/kids-art-challenge/sol-lewitt
[Photo]: https://mail.pauldebevec.com/Thesis/
[Watercolor]: https://grail.cs.washington.edu/projects/watercolor/
[Glitch]: https://networkcultures.org/blog/publication/no-04-the-glitch-momentum-rosa-menkman/
[H]: https://www.tylerxhobbs.com/words/the-rise-of-long-form-generative-art
[Q]: https://www.tylerxhobbs.com/words/the-design-philosophy-of-the-qql-algorithm
[V]: https://verse.works/series/threeface-by-ian-cheng
[D]: https://feralfile.com/series/unsupervised-data-universe-moma-jkn
[M]: https://feralfile.com/series/unsupervised-machine-hallucinations-moma-kxq
[rightsstage]: https://docs.artblocks.io/creator-onboarding/artists/2-staging-and-testing/
[rightsab]: https://docs.artblocks.io/creator-onboarding/artists/faq/
[rightssrc2]: https://raw.githubusercontent.com/ArtBlocks/artblocks-contracts/main/packages/contracts/contracts/archive/GenArt721CoreV3.sol
[rightssquig]: https://www.artblocks.io/collection/chromie-squiggle-by-snowfro
[rightsneo]: https://www.artblocks.io/collection/neophyte-mmxxii-by-sterling-crispin
[rightsnft]: https://www.nftlicense.org/
[rightsfid]: https://www.artblocks.io/collection/fidenza-by-tyler-hobbs
[rightsccnc]: https://creativecommons.org/licenses/by-nc/4.0/
[rightsml]: https://6529.io/about/license
[rightsmeme]: https://6529.io/the-memes/16
[rightsos]: https://opensea.io/collection/thememes6529/overview
[rightscc]: https://creativecommons.org/publicdomain/zero/1.0/
[rightsterms]: https://superrare.com/terms
[rightssr]: https://help.superrare.com/en/articles/10619687-copyright-guidelines
[rightsfaq]: https://www.copyright.gov/help/faq/faq-protect.html
[rightslaw]: https://www.copyright.gov/title17/92chap1.html
[rightsco]: https://www.copyright.gov/ai/Copyright-and-Artificial-Intelligence-Part-1-Digital-Replicas-Report.pdf
[rightshob]: https://www.tylerxhobbs.com/pages/artist-ownership-of-works
[aiH]: https://onlineonly.christies.com/s/future-frequencies-explorations-generative-art-fashion/ai-generated-nude-portrait-7-frame-190-5/189356
[aiS]: https://etherscan.io/address/0x41a322b28d0ff354040e2cbc676f0320d8c8850d
[aiY]: https://ipfs.pixura.io/ipfs/QmaVQaorasxCA7QQJkrhSpQimMcoNdCRBDUjEKQc9dRa9B
[aiV]: https://verse.works/series/genesis-by-claire-silver
[aiE]: https://etherscan.io/address/0xdFDE78d2baEc499fe18f2bE74B6c287eED9511d7
[aiB]: https://docs.botto.com/
[aiD]: https://docs.botto.com/details/bottos-art-engine
[aiR]: https://ryley.studio/i
[aiA]: https://www.artblocks.io/collection/i-by-ryley-oeth
[aiG]: https://raw.githubusercontent.com/ryley-o/I_cVAEGAN/main/README.md
[aiP]: https://arxiv.org/abs/2302.05543
[aiW]: https://arxiv.org/abs/2403.11164
[aiM]: https://arxiv.org/abs/2301.13188
[aiQ]: https://www.rightclicksave.com/article/tyler-hobbs-on-qql-and-the-future-of-generative-art
[aiN]: https://www.newyorker.com/culture/the-weekend-essay/why-ai-isnt-going-to-make-art
