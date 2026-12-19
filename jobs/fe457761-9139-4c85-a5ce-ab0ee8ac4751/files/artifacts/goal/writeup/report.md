# hisdudeness.eth: wallet review for 2026 (D.S.I)

**Window.** From 2026-01-01T00:00:00Z up to, but not including, 2026-12-18T00:00:00Z, on Ethereum mainnet and Base. **Wallet.** The ENS registry and resolver were called at the first Ethereum block of 2026 ([24,136,053](https://etherscan.io/block/24136053), 00:00:11 UTC) and at the last block before the cutoff ([26,653,508](https://etherscan.io/block/26653508)). Some reads also used block 26,653,509. Every read returned the same resolver and the same address, `0x887b86B6B6957F7bbeA88B8CEfD392f39236A88C`. The name did not change, so the review goes ahead. The address is a plain account with no contract code on either chain at either boundary. On Base the window runs from block [40,218,127](https://basescan.org/block/40218127) to block [71,808,121](https://basescan.org/block/71808121).

**How this was put together.** This report combines three merged results, each built from several items that tested one lens. Each figure below comes from those results and keeps their links. Where the results disagree, both readings are given. Money appears only in ranges. Protocols are named. Other wallets are described, never named. Nothing here guesses at the person behind the wallet or at their motives.

**Counting sends.** Sends are counted from the account's nonce: **973 on Ethereum** (nonce 31,744 → 32,717) and **624 on Base** (3,404 → 4,028). The free Ethereum transaction index lists only 972. It leaves out one successful transfer, [nonce 32,704](https://etherscan.io/tx/0xf985ebb0e784efce3b73af08baaa51509ab582303a07534890c2b3f4fbc8fe25). Counts marked "indexed" come from that index alone. [Ethereum 2026 index](https://api.routescan.io/v2/network/mainnet/evm/1/etherscan/api?module=account&action=txlist&address=0x887b86B6B6957F7bbeA88B8CEfD392f39236A88C&startblock=24136053&endblock=26653508&page=1&offset=10000&sort=asc)

---

## 1. The year as patterns, strongest evidence first

### 1.1 A daily December routine with an on-chain calendar: present, high confidence

From 1 to 17 December the wallet made 32 successful direct calls to the Swarmvent Calendar contract: 16 `elf(day,word,amount)` and 16 `take(day)`. It called on every one of the 17 days, and the day argument matched the UTC date. A further 17 transactions approved IMD for that contract. So 49 of December's 68 Ethereum sends belong to this routine. The calendar's code opens each day's door at 00:00 UTC for 86,400 seconds, and 12 of the 16 `take` calls came in the 23:00 UTC hour, just before that day's door closed. The wallet had never called this contract in any earlier year.

- [First calendar call, 1 Dec](https://etherscan.io/tx/0x53be87660f2c8445b14499570202427f3ad96b4be000353aa1554b81edcc48cb)
- [Day-one `take`](https://etherscan.io/tx/0x26cecf787547518eb640c10a3bb07d1951d2f130eb3e03913a97b63cb4f67e70)
- [Day-17 `take`, the last in the window](https://etherscan.io/tx/0x30223e2d9555663c15201978ff8bc185c85f5d4a086543f8b8bd20c2ea20b6bc)
- [Calendar contract code](https://etherscan.io/address/0xa6c835f3791bea91820267155e1291b752128376#code)

**Counterexamples.**
- Both calls happened on only 15 of the 17 days. Day 4 had an `elf` but no `take`. Day 17 had a `take` but no `elf` inside the window.
- Four of the 16 takes came outside the 23:00 hour.
- Only on days 4, 5, 11, 15 and 16 did the wallet's own call reach the funding threshold.
- The deadline explains the timing. It does not show whether a person or software made the calls.

**Earlier years.** None. The contract is new.

### 1.2 Paying for agent work, and buying again after a failed answer: present, high confidence

From 18 October to 16 December the wallet made **36 payments on Ethereum**: 17 direct orders and 19 payments for image prompts. Together they produced 23 IdentityMD Intake requests. None of these payments was on Base (0 of 624 sends). The orders included:

- three website orders;
- four oracle `upgrade` checks;
- two hosting payments, the second a refresh of the first;
- one oracle call that carried two questions;
- three FiveWords words;
- 16 paid calendar `elf` calls.

The behaviour that needs reading is **buying again after an unsuccessful answer**:

- **27 Oct.** Three paid Sworn requests asked the same question. The first two ended with no verdict. The third was verified. See blocks [26,281,372](https://etherscan.io/block/26281372), [26,281,424](https://etherscan.io/block/26281424), [26,284,027](https://etherscan.io/block/26284027), and the verdict at [26,284,048](https://etherscan.io/block/26284048).
- **5–9 Nov.** Four paid shared-fact requests asked the same question. Sworn recorded a miss three times, and each new purchase came after a recorded miss. Only the fourth was stored. See blocks [26,351,518](https://etherscan.io/block/26351518), [26,351,567](https://etherscan.io/block/26351567), [26,357,319](https://etherscan.io/block/26357319), [26,378,459](https://etherscan.io/block/26378459), and the stored result at [26,378,485](https://etherscan.io/block/26378485).

**Counterexamples and limits.**
- Intake reported 20 results and 2 closures without a result. Three of the 20 results failed Sworn's checks.
- The first website request was still unfinished at the cutoff.
- On re-reading, 3 of the sources this item cited (contract-name pages) failed. Contract **names** here therefore carry less weight than the block-level events.
- The events show the order of payments and answers. They do not show why the wallet bought again.

**Earlier years.** Earlier years show only access payments: ENS renewals in 2022–2024 and one subscription in January 2023. Paid agent work did not appear in 2025. It is new in 2026.

### 1.3 Payments signed by the wallet but submitted by another account: present, high confidence in the mechanism

On 21 August the wallet itself [approved Permit2 to spend IMD](https://etherscan.io/tx/0x66c5f28ea2c4942367f9eaede1c84a9a243a9ce2ac156a5bf4182345ab57203d). From 23 October to 17 December, **42 successful x402 `settle` calls** on Ethereum named the wallet as owner, carried its signature, and moved IMD out of the wallet. In every case the IMD went to the same other wallet, which also submitted the call and paid its gas.

- [First settlement](https://etherscan.io/tx/0x73e8886833c29bec0760f6c3f2e89497ed24b5cd8591579e55a01c0f08fb967a)
- [Last settlement](https://etherscan.io/tx/0x4693e3d1cbdc4fffb342e5b2cec27f2d456e3f2805ad2696292ee70407befbc2)

**Sizes.** 41 payments were below 1 IMD and one was between 1 and 5 IMD. The x402 contract had no code at the start of 2026, so this pattern is new this year.

**Counterexamples and disagreement.**
- One item reported "no confirmed x402 settlement". It searched only the wallet's own sent transactions, and these settlements were sent by another account, so both readings hold.
- No matching x402 payment from the wallet appears on Base.
- What the 42 payments bought, and whether a person or software signed each one, is not established.

### 1.4 Chain regimes: a Base burst early in the year, then Ethereum leads: present, high confidence in the counts, moderate in the reading

**391 of the 624 Base sends** fell in January–February: 91 in January and 300 in February. Only 70 came from July to December. On 7 February alone there were 62 sends. They included a 28-send sequence lasting about 33 minutes: 13 approvals, 14 KyberSwap MetaAggregationRouter v2 calls and one Odos call, all successful.

- [Start of the sequence](https://basescan.org/tx/0xf74c8a2eb53e3b417ff76c3c89649ef4f61eda69729b22852f12482cd83b8ad3)
- [The Odos call](https://basescan.org/tx/0xd312a13458d276323b12df5a87a12ee4c2b8433d84253dc4b36cc800b6284282)
- [End of the sequence](https://basescan.org/tx/0x34bf31c23b6763a8ffaed0354fb5948c5d5db8db25c75c96e6d8217e53a344a1)

From 5 to 8 February there were 39 KyberSwap calls on Base. 33 of them turned 31 different tokens into ETH, and 6 went the other way. After a lull in June–July (July: 13 Ethereum and 4 Base sends), activity came back on Ethereum, which reached **205 sends in October** against 11 on Base.

**Counterexamples.** Base never fully stopped. There were sends on 22 November and 13 December ([last Base send](https://basescan.org/tx/0x2fd81d24be6d6b2b03f39b060ebccdd6b9a0fa322054d074185894488cf3b19a)).

**Earlier years.** Base had more sends than Ethereum in both 2024 and 2025. In 2026 Ethereum leads again.

### 1.5 Work done in bursts: present, high confidence in the counts; not a fixed schedule

A session here is a run of sends no more than ten minutes apart. 750 of 973 Ethereum sends and 463 of 624 Base sends were part of sessions with more than one send. Across both chains there were 648 sessions, and the 358 with more than one send held 1,307 sends. One example is an 11-send Ethereum sequence on 5 October: four approvals, three swaps, three staking calls and one `process` call. This looks like one piece of work handled in steps, not 11 separate decisions.

- [Start of the 5 October sequence](https://etherscan.io/tx/0xf904730bec9d0fa455ae9373e183d2f5a657be64ce4a4d65a20e4caf6aec3127)
- [End of the 5 October sequence](https://etherscan.io/tx/0x81714c6220856b2939c73a18c13f0eb770399521e9ceaa4f4d91769559f40612)

Batched router calls show the same habit: 74 of 78 Base Universal Router calls carried more than one command, as did 9 of 18 on Ethereum.

**Counterexamples.**
- 290 of the 648 sessions were a single send.
- Two pauses on both chains lasted longer than seven days: about 9.5 days in March and about 9.2 days from late July to early August.
- There is an evening lean (650 of 1,597 sends, 40.7%, fell between 18:00 and 23:59 UTC). But the other 947 sends, an 11-send sequence at 03:16 UTC on 6 June, and the February afternoon batches on Base rule out a fixed hour.
- No weekday or weekend habit was found either.

**Earlier years.** Batching is not new. In 2025, 74.3% of Ethereum sends and 73.9% of Base sends were in multi-send sessions. Multi-command router calls were also common in 2023 (787 of 880) and 2024 (195 of 206).

### 1.6 Bridging through Relay as a steady habit: present, high confidence in the use, moderate on destinations

The wallet made 62 Relay `depositNative` calls on Ethereum and 65 deposits on Base, and all the Ethereum calls succeeded. Single Ethereum deposits ranged between 0.001 and 0.5 ETH, and most were between 0.001 and 0.05 ETH. A second route moved FrenPet FP through a LayerZero adapter on Base: eight adapter sends from September, followed by 87 BridgedFP calls on Ethereum.

- [First Ethereum Relay deposit, 2 Jan](https://etherscan.io/tx/0x63cac83557943fbfba74206f8ff17afb3a2427facefd966d6915052be51d67d8)
- [First Base Relay deposit](https://basescan.org/tx/0x550f4585fd4954311eb4c2f8a5dade20e952831fef57517eb9f95426cf3593b6)
- [Base OFT `send()`](https://basescan.org/tx/0xa7e9948f2f1ab4e29b8779ca29349a55711d4c48d031893026ab68030750f826)

**Counterexamples.** Only 19 of 60 Ethereum deposits that were checked were followed by a rise in this wallet's Base balance within ten minutes ([a January deposit with no rise](https://etherscan.io/tx/0x0b957ce56e4e3e39e91f8713ad3f23327708caba89bf09a98a4c93409a2a801e)). On the Base side, 2 of 30 deposits were followed by a rise on Ethereum. A balance check is not proof of where the money went.

**Earlier years.** In the same window of 2025 the wallet made 20 Relay deposits (22 over the whole year). In 2023–2024 it used the official Base bridge contracts, and in 2026 it made zero calls to them.

### 1.7 Many protocols, used in short campaigns: present, high confidence on Ethereum

The wallet's indexed Ethereum sends went to **157 counterparties**: 146 contracts and 11 plain wallets. The largest took about 9% of sends, the top five 31% and the top ten 48%. **121 of the 157 were new in 2026**, and they took 533 of the 973 sends. A small core kept recurring: Relay, 1inch, KyberSwap, Uniswap, Seaport, WETH and a forwarding contract. Around that core came short campaigns:

- an NFT-staking contract and OnChain Citizens, 14 April to 17 May;
- BridgedFP, August to December;
- the calendar in December.

Examples: [1inch swap](https://etherscan.io/tx/0x4ba7811686fd7f65048e87991c80592ac12212debae68bf013a6463b8eb12a61), [OnChain Citizens mint](https://etherscan.io/tx/0x31be74fd4a47116cf0695f31766b4258f8eb1e185d9bb735a28f3a808dfd8cc4), [NFT-staking call](https://etherscan.io/tx/0x50ad030efbdf858595c3e506fa34d18f28709ab4f4460e4e82661fac3c36d95a).

**Counterexamples.**
- Only 55 of 973 sends went to plain wallets, and four of those were sends to itself.
- 18 Ethereum sends failed.
- The recurring core shows that the wallet was not purely restless.

**Earlier years.** The largest counterparty's share was about 51% in 2020 (mostly Uniswap V2), 7% in 2022, 13% in 2025 and 9% in 2026.

### 1.8 Buying new tokens within a day of their launch: present, high confidence in the timing; "entering before the peak" not established

Of 93 tokens the wallet appears to have bought, **60 were first bought within 24 hours of their contract being deployed**: 15 of 29 on Ethereum and 45 of 64 on Base. 57 of the 59 Base tokens that were both deployed and bought in 2026 were first bought between 27 January and 9 February.

- [CLAWD entry](https://basescan.org/tx/0xe829e5a341f9df8d6112d7515e836e2802ba3242d56b5efa8cc4c6656bb40b7c)
- [STARKBOT entry](https://basescan.org/tx/0xc92e7864c5cbc3450af8b2d70efd21cee17488802750f99d78293a9776270606)
- [IMDSTR entry](https://etherscan.io/tx/0xfba9d6c8dde50a05a08a9a656471fef5385781f660102bb54b2432ca20ae4e39)

**Counterexamples.**
- 33 of the 93 do not fit the rule: 10 had been deployed before 2026, and 23 were bought more than a day after deployment.
- BNKR had been trading in a pool since 2024.
- [FWA was bought about 34 days after it was deployed](https://etherscan.io/tx/0xd67b0693b0c4f62a01530083a878bd349cbd205679a726f8e2560c8a430a2525).
- The first 2026 buys of PNKSTR, REKT and VIBESTR came after highs those tokens had reached in 2025.

**Earlier years.** In 2025, 53 of 108 first buys came within a day of deployment. What is new in 2026 is how concentrated the buys were in time, not the behaviour itself.

### 1.9 NFTs: minting, small purchases, selling into bids, and game round trips: present, high to medium confidence on Ethereum, partial on Base

On Ethereum in 2026 the wallet sent 94 mint transactions and made 19 purchases. Paid mints came to between 0.1 and 0.5 ETH in total, and so did purchases, each below 0.1 ETH. The wallet also accepted 21 bids, which brought in between 0.1 and 0.5 ETH in total, each below 0.05 ETH. Much of the quick NFT turnover was game mechanics: On-Chain Monsters and OnChain Citizens moved into game contracts and back.

- [CypherWorms purchase on Seaport](https://etherscan.io/tx/0xf197caea552c9300b866ac3edc74cd6fb2d98aa398c28dcd226980ae868183f1)
- [First accepted bid](https://etherscan.io/tx/0x4f82ed44b6e6f81c010ad2f047f10d98c70f885a3175551d3ae8b0aa9bf90101)
- [Quick NIGHT FROGS exit, about a day after the mint](https://etherscan.io/tx/0xa75999082d2e063c43173ca3d38b773f5e1e255cc3f2a24a8bca7af3b2eb81f7)

**Counterexamples.**
- 103 of 225 positions acquired in 2026 were still held, including the 32 calendar tokens. This figure is provisional, because the Base NFT scan ended on 9 November.
- 213 Base ERC-1155 mints arrived from another account and are not counted as the wallet's collecting.
- 11 ENS tokens left the wallet in burns sent by another address.
- No NFT profit or loss range can be given.

The rule that a received token is not a choice follows the [D.S.I NFT collecting reference](https://api.imd.fun/artifacts/45d175386d55ac6eb21e93a1ab3ab970885f71f0c83e2b40b35a9b11fed45f50).

**Earlier years.** Inbound Ethereum NFT transfers counted 3,958 in 2021, 3,340 in 2022, 2,184 in 2023, 195 in 2024, 79 in 2025 and 282 in 2026 up to the cutoff ([2026 ERC-721 index](https://api.routescan.io/v2/network/mainnet/evm/1/etherscan/api?module=account&action=tokennfttx&address=0x887b86B6B6957F7bbeA88B8CEfD392f39236A88C&startblock=24136053&endblock=26653508&page=1&offset=10000&sort=asc)). A second indexer gives slightly different figures for 2021–2024: 3,953, 3,332, 2,140 and 189. So 2026 rebounded from 2025 but stayed far below 2021–2023.

### 1.10 Claims, check-ins and rewards in bursts: present on Ethereum, medium confidence in the year total

91 of 973 Ethereum sends were claim-type calls, spread over 36 contracts. The total is medium confidence because the index it was counted from failed when re-read. 68 of the 91 fell in April, May, October and December. In October and November, 13 claims went to 13 Merkle-style distributors, five of them on 9 October. There were nine spaced veGWEI-type reward claims from February to September and a four-day check-in run in August.

- [Gas-rebate claim, 21 Jan](https://etherscan.io/tx/0x4950e7f57f083553701a06fcdae37299ac3be3861c104553c0253a32ba06a11d)
- [Distributor claim, Oct](https://etherscan.io/tx/0xcc5d72ce64ceeb41a207bcc021023eb94dc8421d625f084818b15c1fb1aab7f2)
- [Check-in, Aug](https://etherscan.io/tx/0x8ccdc910e38ad21068b5085b315a6915e0aec73bece0ef3378d4df5229efebc6)

**Counterexamples.**
- July had no claims. January, March and June had one each.
- The check-in run stopped after four days.
- Only 1 of the 151 claim, stake and check-in calls examined failed.
- No claims were sent on to other wallets.
- Base claims were not counted.

**Earlier years.** Five claim-type sends from mid-June to the end of 2025. Earlier periods were not classified.

### 1.11 Small staking inside niche ecosystems, with no mainstream lending: present but minor, high confidence on Ethereum

About 110 Ethereum sends (10–12%) were staking, vault, liquidity or borrowing actions. A second count of successful stake, deposit, redeem, unstake and claim calls gives 117; the definitions differ. The episodes:

- **veGWEI.** Lock extensions in January, then claims.
- **SushiSwap.** In February the wallet closed an old 2021 liquidity position worth dust.
- **NFT staking.** Two loops of stake, harvest and restake from March to May.
- **Quarterly stake.** Stakes on one contract in July and October, carried on from 2025.
- **StakedIMD vault.** Seven deposits in September, then partial redemptions of 5–15%.
- **Memecoin staking.** Stakes of five small tokens in October and November.
- **One collateralised loan, 14 November.** The wallet posted between 10 and 100 sIMD, drew between 100 and 1,000 imdUSD, and repaid it 2 h 46 min later.

[StakedIMD deposit](https://etherscan.io/tx/0x9b64dcf5fb6510d169277a7fefef8f010f1e33955861e113649b3854376a620c)

**Counterexamples and limits.**
- Two of about 110 failed.
- Six of the sources cited for this lens failed on re-reading. Claims that rest only on a contract label carry less weight than the transaction hashes.

**Earlier years.**
- 2020–21: heavy liquidity farming, about 520 Uniswap V2 liquidity calls a year.
- 2022–24: loans against NFTs, repaid over months.
- 2025: exits from old positions.
- 2026: small staking.

### 1.12 Approvals got tighter, but old permissions stayed open: present, high confidence for the grants, medium for the inventory at the cutoff

In 2026, 159 of 163 direct Ethereum approvals and 119 of 132 Base approvals were for exact amounts. All 13 unlimited approvals on Base went to Permit2 in January–February. Ethereum had 4 unlimited approvals: three to Permit2 and one to KyberSwap.

- [Base Permit2 unlimited approval](https://basescan.org/tx/0x7095e3bc4e336013fc5ace4b2d74a6aad6564639a52f1770ee12896428a99847)
- [Exact USDT approval on Ethereum](https://etherscan.io/tx/0xc495f6584c6475aab173ab40860db87241d2404f37b31137d8bbe1ab9f98d0fb)
- [October KyberSwap unlimited approval](https://etherscan.io/tx/0xed830f8922012aa9524d91a4b71866dcdc3d4de3238a5386f9e90bf0c624da38)

**Counterexamples.**
- 17 unlimited token approvals and 12 NFT operator grants were reported still open at the cutoff.
- The wallet made no dedicated token revocation in 2026, and only 2 NFT operator grants were switched off.

**Earlier years.** On Ethereum, unlimited approvals fell from 44 in 2025 to 4, and NFT operator grants from 88 to 12. Part of this fall follows the lower activity.

### 1.13 First sales came sooner for gains than for losses, but not as a simple rule: moderate confidence

The 50 positions first sold in 2026 were matched to their buys. The median time from buy to first sale was 92 hours for gains and 160 hours for losses. However, 9 of 10 first sales at a gain were trims that left most of the position. By contrast, 34 of 40 first sales at a loss emptied it. The sample is concentrated: on 7 February the wallet sold 14 losing positions and one winning one.

- [Trim 1.77 h after entry, pool price up between +200% and +500%](https://basescan.org/tx/0xd12583151957650f4ce62765bbda5d2bd3ec79321dda7384cdd5acdafddf8ae6)
- [First sale of a loss, down between −90% and −100%, block 41,841,519](https://basescan.org/block/41841519)

### 1.14 ETH bought on dips: moderate confidence in the direction; no general buy-dips, sell-strength rule

A dip or rise here means a move of at least 10% against the seven-day close. The wallet bought ETH on all 18 dip-only days on which it traded ETH, but it also bought on 9 of 10 rise-only days. Across single transactions, 71 fit "buy dips or sell strength" and 47 go against it.

- [USDT→ETH swap, 2 Feb](https://etherscan.io/tx/0xd9da370619ae7769d5e134037a1baa6532c9e57d9cc82aaad6bc567f783c0271)
- [Base round trip, 30 Jan](https://basescan.org/tx/0xf169ac0e084374fae9656cb78ad3370789716dabf2daa4892e598f88b8080581)

**Counterexamples.** All 33 dip-only ETH sales happened on five dates within the February burst on Base. On tokens with a usable price, 41 trades went against the rule and 28 fit it.

### 1.15 Reaction to market moves and to closed trades: unclear, low confidence

- **Drops.** 163 of 230 Base swaps (71%) fell within 72 hours after an ETH drop day. But the drop windows covered most of 20 January to 13 February, which is when the Base burst happened anyway.
- **Large BTC moves.** Only 2 of the 4 large quarterly BTC moves were followed by more activity.
- **After a closed trade.** After a sale at a gain, Ethereum activity in the next three days fell on 3 of 4 dates. After a sale at a loss, it rose on 7 of 13 dates. One sale of HANTA returned between +150% and +175%, and the rest of the position sold for between −90% and −80%; activity fell after both. Six sources for this lens failed on re-reading.

[HANTA sale, 7 May](https://etherscan.io/tx/0x3e9a2ebc822d1d89e09a0a56cbc6cba0f0999b41ae49c4aa7ef362f89b2067d0) · [HANTA sale, 18 May](https://etherscan.io/tx/0xb76d3d55ad114138b76d0bf61a4b00953b8643d41da67f91e00e6afb6187ad12)

---

## 2. The frame: activity, fees, chains, results

| Measure | Ethereum | Base |
|---|---|---|
| Sends (failed) | 973 (18) | 624 (19) |
| Active days (UTC) | 191 | 126 |
| Distinct contracts called | 146 | 102 |
| Swaps | 89 (29 in October) | 230 (195 in Jan–Feb) |
| Bridge sends | 79 (Relay, BurnExecutor) | 65 Relay + 8 LayerZero |
| Fees paid | between 0.1 and 0.25 ETH; a separate calculation gives 0.11–0.12 ETH | between 0.001 and 0.005 ETH; a separate calculation gives 0.003–0.0031 ETH, including L1 fees |
| Weekend share / night share (00–06 UTC) | 0.30 / 0.15 | 0.33 / 0.19 |
| Busiest hour (UTC) | 19:00 (91 sends) | 13:00 (70 sends) |

Across both chains the wallet sent 1,597 transactions on 220 days. The Ethereum fee estimates agree, and the narrower one sits inside the wider range.

**Gas.** About 60 Ethereum sends were sampled from the first and last weeks. Their priority tips fall into two bands, about 0.1–0.2 gwei and 0.5–0.7 gwei. One legacy transaction is an outlier, at between 2 and 2.5 gwei.

**Results, in ranges only.**
- **Ethereum holdings of ETH and stablecoins:** between 50 and 100 USD at the start of the year, under 5 USD at the end.
- **Base holdings of ETH and stablecoins:** under 1 USD at both ends.
- **NFTs on Ethereum:** paid mints, purchases and accepted bids each came to between 0.1 and 0.5 ETH.
- **Plain sends to a forwarding contract:** between 1 and 5 ETH over the year.

No overall return or net worth can be given. Most of the tokens held had no reliable price.

---

## 3. 2026 against earlier years

| Year | Ethereum sends | Ethereum active days | Base sends | Base active days |
|---|---|---|---|---|
| 2020 | 8,021 | 210 | — | — |
| 2021 | 11,112 | 362 | — | — |
| 2022 | 5,006 | 352 | — | — |
| 2023 | 5,017 | 344 | 312 | 53 |
| 2024 | 997 | 205 | 1,222 | 177 |
| 2025 | 1,591 | 249 | 1,870 | 249 |
| 2026 (to cutoff) | 973 | 191 | 624 | 126 |

Within the same 1 January–18 December window, 2025 had 3,407 sends on 305 days, against 1,597 on 220 days in 2026. Ethereum fell from 1,541 to 973 sends and Base from 1,866 to 624.

What changed in 2026:
- **Volume.** This was the wallet's lowest Ethereum year on record.
- **Chains.** Ethereum took back the lead from Base.
- **Timing.** The evening share rose from 26.2% to 40.7%. Two pauses longer than a week appeared on both chains; the 2025 window had none.
- **New this year:** paid agent work, signed payments submitted by another account, and the calendar routine.
- **Bridges.** The wallet moved from the official Base bridge to Relay.
- **DeFi.** Large-scale liquidity farming gave way to small staking.
- **Approvals.** Fewer unlimited approvals.

What did not change:
- clustering into sessions;
- batched router calls;
- buying tokens soon after their launch;
- the quarterly stake.

The 2026 Ethereum and Base counts are bounded by archive nonce reads at the [2025](https://etherscan.io/block/21525891) and [2026](https://etherscan.io/block/24136053) boundaries. Earlier years were compared, not reviewed.

---

## 4. Against the 2026 benchmark of active wallets

The benchmark is published: 1,190 rows, reduced on 2026-12-19 ([datasets](https://api.imd.fun/goals/e7635917-9e1c-46d0-97d3-31ba5f276355/datasets)). It holds 200 measured wallet rows per chain. Wallets with more than 5,000 sends were skipped. Two results placed the wallet in two ways, and both are given here.

**Among measured wallet rows that report the field:**
- **Ethereum sends:** more than 148 of 176 rows, about the **84th percentile**.
- **Base sends:** more than 105 of 170 rows, about the **62nd percentile**.
- **Ethereum active days:** more than 155 of 165 rows, about the **94th percentile**.
- **Base active days:** more than 116 of 143 rows, about the **81st percentile**.

**With the benchmark's own weighting:**
- **One weight per wallet.** The wallet is in the **99–100 band** for every volume measure on both chains: sends, active days, contracts, fees, swaps, NFTs in and out. The median benchmark wallet sent one transaction.
- **One weight per transaction.** On Ethereum the wallet is in the 75–99 bands: sends 75–90, active days 90–95, and contracts, swaps and NFTs 95–99. On Base, sends fall in the 50–75 band, against a sampled median of 321.

**Bridging.** The wallet bridged on both chains. Only 6.5% of Ethereum benchmark wallets and 2.0% of Base benchmark wallets did.

**Where it does not stand out.**
- **Weekend and night shares:** 50–75 band.
- **Holdings at the end of the year:** 75–90 band, and the change on Ethereum is in the bottom 0–10 band.

**The one unusual measure beyond volume** is Base swaps after a drop: 0.71, above the benchmark's maximum of 0.67. As section 1.15 explains, this coincides with the February burst and is not evidence of a reaction.

**First year.** The wallet's first year, 2020, is earlier than 160 of the 164 Ethereum rows that report one.

**Limits.** These are positions within a sample, not population ranks. The benchmark has no field for paid services, signed payments, claims, approvals, copying or gas bidding, so those lenses get no percentile.

---

## 5. Lenses that found nothing

These are results:
- **Mainstream lending** (Aave, Compound, Morpho, Spark, Maker/Sky, Fluid): 0 cases on either chain.
- **New AMM liquidity:** 0 positions opened.
- **DeFi positions on Base:** none.
- **A bot on a fixed daily timer:** none. None of the 41 gaps between x402 settlements falls within an hour of 24 h.
- **A fixed personal hour, or a weekday or weekend habit:** not established.
- **Paid services or x402 payments sent from the wallet on Base:** 0 of 624.
- **Paid agent work in 2025:** none.
- **EIP-7702 delegation:** none at the 51 sampled blocks per chain. **Permit2 lockdown:** none found.
- **Spreading claims across many wallets:** no evidence in the decoded set.
- **Copying another wallet:** unclear. No test was run.
- **A general buy-dips, sell-strength rule:** unclear (see 1.14).
- **Entering before the peak across the wallet's buys:** unclear (see 1.8).
- **Waiting for cheap gas or paying for urgency:** unclear.
- **A reaction after gains or losses:** unclear (see 1.15).

---

## 6. What could not be read

- **Base history.** No free index serves Base transaction history. This matches the [D.S.I free-source study, 4–5 Dec 2026](https://github.com/Identity-md/research/blob/b26305dd1dfbf89a90118812f09fdbabb73a8c6e/jobs/d6e3aaf9-b4e8-49c1-9722-aa74c6e1a8a2/files/artifacts/goal/writeup/report.md). Base was rebuilt from nonces, blocks and log scans. The Base NFT scan stops on 9 November, so its counts are lower bounds. Base claims were not counted.
- **Traces and internal ETH transfers.** Not read.
- **Bridge destinations.** Not decoded.
- **State at the cutoff.** Open positions and the loan's collateral were not read from contract state.
- **Other-sender outflows on Base.** 48 Base transactions sent by other accounts move tokens out of the wallet. How they were authorised was not read.
- **What the x402 payments bought.** Not known.
- **Prices.** Most niche tokens have no reliable price, so no overall return or NFT profit or loss can be given.
- **Spender labels.** The spenders of open approvals were not classified, so "no malicious spender" cannot be claimed.
- **Sources that failed on re-reading.** Some cited sources did not hold when read again: six for the DeFi lens, three for the paid-services lens, six for the exit-response lens, and others for the timing, gas, security and claims lenses. Claims that rest only on those sources carry less weight.
- **Out of scope.** Other chains, off-chain orders, exchanges, signatures never submitted, and the person or motive behind the wallet.
