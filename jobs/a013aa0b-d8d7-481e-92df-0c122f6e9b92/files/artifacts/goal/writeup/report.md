# D.S.I field guide, part 2: tracing funds through cross-chain bridges

For an investigator who must follow one transfer from its source chain to where the money lands and show every link in a chart someone else can check. It extends the earlier [D.S.I field guide to tracing crypto assets](https://github.com/Identity-md/research/blob/24fd230f909a436eff88e26cf08d3cbab66d2d48/jobs/25f1ab7b-7591-4eb3-837b-a27d3728c4e1/files/artifacts/goal/writeup/report.md) (the "prior guide"): its evidence key, ledger fields, chart checklist and Across exhibit are used by reference and not repeated.

**Evidence key, per claim.** **C** = read from a chain record. **S** = stated by a service (index, status API, docs, registry). **H** = inference. Two C legs paired by an API are C + C + an **S join**; paired by amount and time, an **H join**. A join is C only when the same scoped identifier (or bytes that hash to it) is read on both chains.

**Checks.** **D** = checked live on 2026-12-05 UTC by the goal's research item named in brackets (section 7). **W** = re-run while writing (2026-12-05 02:58-03:04 UTC, no key): the lookup, given only the source hash, returned the destination hash shown, and receipts were re-read on public RPCs. Each table's check date covers D and W; section 6 lists what W could not re-read. Addresses are S (project docs) unless an example exercised them. No person is named. The goal built no code: there is no repository or commit to name.

**Notation.** sel = function selector, t0 = event topic0, `t1..t3` = indexed topics. Hashes carry the chain id (`1:` Ethereum, `10:` OP, `56:` BNB, `137:` Polygon, `8453:` Base, `42161:` Arbitrum One, ...) or `SOL:`, `TRON:`, `BTC:`. Times are UTC.

## 1. Quick start: an unknown bridge transaction

1. **Pin the source debit.** Receipt, block, finality; traces or inner instructions if nested; for Bitcoin every output and the OP_RETURN. Keep sender, fee payer, router, vault and intended beneficiary as separate roles.
2. **Recognise the transport, walking inward.** Match emitter and t0/sel against section 2. Aggregator events (`LiFiTransferStarted`, `RangoBridgeInitiated`, a Socket routeId) are breadcrumbs: find the underlying bridge's own deposit event in the same receipt. A plain transfer to an EOA with a coded amount tail, or to a fresh address that is later swept, suggests a maker bridge or deposit channel (2.21, 2.22, 2.25, 2.27).
3. **Extract the scoped link field** (deposit id, nonce, GUID, message id/hash, order id, transfer id, encodedSwap, memo, VAA tuple) with its scope (emitter, domain/EID, version). Some link fields are not on the source chain: the CCTP V2 nonce, the Chainflip swap request id, Rhino's and Owlto's pairing.
4. **Run the source-hash lookup** from the table. Log URL, HTTP status, key requirement, time. A hit is **S**. "Empty", "error", "blocked" and "needs key" are four different results, and none means "no transfer".

| The lookup takes | Bridges (keyless and answering at W unless noted) |
|---|---|
| the source tx hash | CCTP (Iris), LayerZero Scan (Stargate, OFT, USDT0, Allbridge OFT lane), Wormholescan, Mayan, Axelarscan (two calls), CCIP, Hyperlane, deBridge DLN, Synapse, Celerscan, THORChain/Maya Midgard, Chainflip, Allbridge Core, Symbiosis, LI.FI, Socket V3, Across, Owlto, Scroll, OP Blockscout, ZKsync RPC |
| its own id, decoded from the source receipt | Meson (encodedSwap/swapId), cBridge gateway (transferId), Relay status (requestId, not orderId), Polygon PoS (state id) |
| a key or login | Relay `requests/v3`, Squid, Rhino (JWT), Rango, Socket v2 status |
| nothing usable at W | Hop (HTTP 530), Orbiter API (refused before any HTTP answer: untested, not "empty"); Arbitrum, Linea and Polygon PoS have no keyless source-hash API (derive or scan) |

5. **Prove it on chain.** Search the destination emitter for the same field (`eth_getLogs` with the id as topic in a bounded window, a Solana PDA or signature history, a Bitcoin output script) and read the receipt. Same scoped id + matching asset, amount and recipient = **C join**. Where the destination carries no reference (Owlto, Rhino, direct makers) the join is S at best, otherwise H (section 3).
6. **Read the release.** Whoever submits it (relayer, executor, solver, filler, bonder, LP, vault) is never the next hop. Follow the asset actually credited: through arrival swaps, unwraps and same-transaction forwards, to the holder. Refunds, solver reimbursement, gas drops and fees get their own branches.
7. **Chart it** (section 5): movement edges per chain (C), one zero-principal join edge per protocol link with its grade, stop at a credited holder or a stated cutoff.

## 2. Bridge tables

### 2.1 Arbitrum native bridge (Nitro) - [arbitrum]

| Where | 1 <-> 42161 (Nova listed, not exercised). L1 Inbox `0x4Dbd4fc535Ac27206064B68FfCf827b0A60BAB3f`, Outbox `0x0B9857ae2D4A3DBe74ffE1d7DF045bb7F96E4840`, gateway router `0x72Ce9c846789fdB6fC1f34aC4AD25Dd9ef7031ef`, L2 custom gateway `0x096760F208390250649E3e8763348E783AEF5562`. Source: https://docs.arbitrum.io/arbitrum-essentials/reference/contract-addresses |
|---|---|
| Deposit | sel `0xd2ce7d65` outboundTransfer, `0x439370b1` depositEth. `InboxMessageDelivered` t0 `0xff64905f73a67fb594e0f940a8075a860db489ad991e032f48c81123eb52d60b`, t1 = message number -> ticket id = keccak(0x69 ++ RLP(...)) = the L2 **creation** tx hash -> `RedeemScheduled` t0 `0x5ccd009502509cf28762c67858994d85b163bb6e451f5e9df7c5e18c9c2e123e`, t2 = the **redeem** tx that delivers (OffchainLabs/arbitrum-sdk @cbb96c6f `ParentToChildMessage.ts`). Withdrawal: ArbSys `L2ToL1Tx`, t3 = position -> Outbox `OutBoxTransactionExecuted`, position in **data**. |
| Lookup | No source-hash API. Derive the hashes, then `eth_getTransactionReceipt` at `https://arb1.arbitrum.io/rpc`; a creation receipt can be `null`: use `eth_getBlockReceipts`. Withdrawals: bounded `eth_getLogs` on the Outbox (old ranges need an archive node). |
| Release | The L2 gateway mints inside the redeem tx; ticket creation moves no tokens; a failed auto-redeem can be redeemed later by anyone; spare ETH returns to the refund address. On L1 the Outbox caller is not the beneficiary. |
| Example (C) | 1:`0x6b36cd98d91620d9e7477bfe16568ce056171835c4cc118478687c15b27e7263` (2026-09-13, 705.940891 USDC, message 2562562) -> creation 42161:`0xaa9aefb5efaee23147be6b4e1f0e59c2e717f430558d06e8f73e705af06138eb` -> redeem 42161:`0x752d6162e4e4d1ce337991cc8a6e71c08893b41380d85f9fd574be277af536d0` (USDC.e to `0x07ae8551be970cb1cca11dd7a11f47ae82e70e67`). A withdrawal pair (position 168206) is in [arbitrum]. Checked 2026-12-05. |

### 2.2 OP Stack: Base and OP Mainnet - [native-audit]

| Where | 1 <-> 8453: OptimismPortal `0x49048044D57e1C92A77f79988d21Fa8fAF74E97e`, L1StandardBridge `0x3154Cf16ccdb4C6d922629664174b904d80F2C35` (https://docs.base.org/base-chain/network-information/base-contracts). 1 <-> 10: Portal `0xbEb5Fc579115071764c7423A4f12eDde41f106Ed`, bridge `0x99C9fc46f92E8a1c0deC1b1747d010903E884bE1` (github.com/ethereum-optimism/superchain-registry). L2 message passer `0x4200000000000000000000000000000000000016`. |
|---|---|
| Deposit | `bridgeETHTo` sel `0xe11013dd`; Portal `TransactionDeposited` t0 `0xb3813568d9991fc951961fcb4c784893574240a28925604d09fc577c55bb7c32`. The L2 tx hash is **derived** from the L1 block hash and log index (https://specs.optimism.io/protocol/deposits.html). Withdrawal: sel `0x32b7006d`; `MessagePassed` gives withdrawalHash -> L1 `WithdrawalProven`, then `WithdrawalFinalized(bytes32,bool)` t0 `0xdb5c7652857aa163daadd670e116628fb42e869d8ac4251ef8971d9e5727df1b`, t1 = withdrawalHash. |
| Lookup | Deposit: receipt by derived hash at `https://mainnet.base.org`. Withdrawal: GET `https://explorer.optimism.io/api/v2/transactions/{l2Hash}` -> `op_withdrawals[].l1_transaction_hash` (S; W: 200, finalize hash returned); C by Blockscout `module=logs&action=getLogs` on the Portal with `topic1={withdrawalHash}`. |
| Release | Deposit: a system tx credits the L2 recipient, no relayer. Withdrawal: prove and finalize are two L1 txs by any caller; `success=false` means no payout yet. ERC-20 not exercised. |
| Example (C) | 1:`0x23e4630119fbd3b776f236afcda2c4a349bce94a47cbb41e395c1527f5d99015` (2026-12-05 00:00:59, 0.2 ETH) -> 8453:`0xe2a346159911af2d0d85d05daa4a75054ff1e12873bf6b58939d25d1be92aec1` (00:03:52). Withdrawal 10:`0xadb690f83f0324c811f4bd170c7fceb1323e3fd8adf32e3c2989d699c3db48df` (2026-11-24, 0.015 ETH) -> finalize 1:`0xc80cfcf93a9b85a1816b78a67d9c3f656b83a62e61b81c3cfa7f438d9a79da93` (2026-12-04). Checked 2026-12-05. |

### 2.3 ZKsync Era - [native-audit]

| Where | 1 <-> 324 (other ZK-stack chains not exercised). Bridgehub `0x303a465B659cBB0ab36eE643eA362c509EEb5213`, Era diamond `0x32400084C286CF3E17e7B677ea9583e60a000324`, L1 Nullifier `0xD7f9f54194C633F36CCD5F3da84ad4a1c38cB2cB`. Source: matter-labs/zksync-docs `30.zk-chain-addresses.md`; ABI matter-labs/era-contracts `IMailbox.sol`. |
|---|---|
| Deposit | `requestL2Transaction` sel `0xeb672419`; `NewPriorityRequestId` t0 `0x779f441679936c5441b671969f37400b8c3ed0071cb47444431bf985754560df`, t2 = the L2 tx hash. Withdrawal: L2 `withdraw(address)` sel `0x51cff8d9`; link = (chain, batch, message index) from the proof; L1 `finalizeEthWithdrawal` sel `0x6c0960f9`. |
| Lookup | POST `https://mainnet.era.zksync.io` `zks_getL2ToL1LogProof [hash,0]` (W: batch 520985, id 7). GET `https://block-explorer-api.mainnet.zksync.io/transactions/{hash}` gives status, but its `executeTxHash` is the batch execute, **not** the payout: find the payout among the recipient's L1 internal transfers and match the proof arguments. |
| Release | Deposit: L2 mint; a failed priority call needs its own L1 claim. Withdrawal: anyone may finalize; ETH leaves the L1 vault by internal call. |
| Example (C) | 324:`0xe940f5f688885cba51c89c11710ad841e19797625640fd1183412a643ca06a1c` (2026-12-01 18:30:02) -> 1:`0xe048227caca7657031768e17b7bc4fc0747f7b02741c309f85f4bb3bf8e57e11` (2026-12-02 21:48:59), id (324, 520985, 7), 0.42439 ETH to `0x0417BEEc20510b679ec207a0eE12720EE924B772`. Checked 2026-12-05. |

### 2.4 Linea - [native-audit]

| Where | 1 <-> 59144. MessageService L1 `0xd19d4B5d358258f05D7B411E21A1460D11B0876F`, L2 `0x508Ca82Df566dCD1B0DE8296e70a96332cD644ec`; TokenBridge L1 `0x051F1D88f0aF5763fB888eC4378b4D8B29ea3319`. Source: LFDT-Lineth/lineth-monorepo @274470ad `contracts/deployments/addresses/mainnet.json`. |
|---|---|
| Deposit | `sendMessage` sel `0x9f3ce55a`, `bridgeToken` `0x522ea81a`; `MessageSent` t0 `0xe856c2b8bd4eb0027ce32eeaf595c21b0b6b4644b326e5b7bd80a1cf8db72e6c`, t3 = message hash -> `MessageClaimed(bytes32)` t0 `0xa4c827e719e911e8f19393ccdb85b5102f08f0910604d340ba38390b7ff2ab0e`, t1 = same hash. |
| Lookup | No project API. `eth_getLogs` on the other side's MessageService with `[MessageClaimed, hash]` at `https://rpc.linea.build` (C). `https://blockscan.com/tx/{hash}` (S) paired 7 of 8 in D, one with a wrong holder; at W its HTML lacked the claim hash. |
| Release | A postman or the user claims; the token bridge completes inside the claim. Anchoring precedes payment: require the claim. Native USDC uses CCTP (domain 11). |
| Example (C) | 1:`0xcef9b5f23128ae571481733f4cc83c5332a4bac1e6cd8fe77bc021a624a62c41` (2025-12-27 19:20:47, ETH) -> 59144:`0xf7ed031a46c4a36f4f2b85d3ecf2c5d4a469209f75d710fbbbe42f2efa531820` (19:35:10), hash `0xa4cf9c2527edbb46c962316ce931cd2018d43a6b179b7902307f23e1be2ff47d`. Checked 2026-12-05. |

### 2.5 Scroll - [native-audit]

| Where | 1 <-> 534352. L1/L2 ScrollMessenger `0x6774Bcbd5ceCeF1336b5300fb5186a12DDD8b367` / `0x781e90f1c8Fc4611c9b7497C3B47F99Ef6969CbC`; L1 ETH gateway `0x7F2b8C31F88B6006c382775eea88297Ec1e3E905`. Source: https://docs.scroll.io/en/developers/scroll-contracts/ |
|---|---|
| Deposit | `depositETH` sel `0x9f8420b3`, `withdrawETH` `0xc7cdea37`; `SentMessage` t0 `0x104371f3b442861a2a7b82a070afbbaab748bb13757bf47769e170e37809ec1e` -> message hash = keccak of the encoded `relayMessage(from,to,value,nonce,message)` -> `RelayedMessage(bytes32)` t0 `0x4641df4a962071e12719d8c8c8e5ac7fc4d97b927346a3d7a335b1f7517e133c` (or `FailedRelayedMessage`). |
| Lookup | POST `https://mainnet-api-bridge-v2.scroll.io/api/txsbyhashes` body `{"txs":["{sourceHash}"]}` -> `counterpart_chain_tx.hash` (S; W: 200). Its `claimable:true` flag was wrong for two claimed withdrawals in D: the chain wins. |
| Release | L1->L2 is executed by an L1-message tx; L2->L1 needs a proof claim whose caller need not be the beneficiary. |
| Example (C) | 1:`0x4a645e22ad3bfe8587a52b453fe234e3abb36c0acb85dffac5a719157e973ab4` (2026-12-03 22:42:11, 0.001 ETH, queue index 999456) -> 534352:`0x6f0517be0b7dbc518a939b9839b4200df0db5de604f43830ede72f74f57e9342` (22:59:45). Checked 2026-12-05. |

### 2.6 Polygon PoS - [native-audit]

| Where | 1 <-> 137. RootChainManager `0xA0c68C638235ee32657e8f720a23ceC1bFc77C77`, ERC20Predicate `0x40ec5B33f54e0E8A33A975908C5BA1c14e5BbbDf`, StateSender `0x28e4F3a7f651294B9564800b2D01f35189A5bFbE`. Source: github.com/maticnetwork/pos-portal |
|---|---|
| Deposit | `depositFor` sel `0xe3dec8fb`, `depositEtherFor` `0x4faa8a26`; `StateSynced` t0 `0x103fed9db65eac19c4d870f49ab7520fe03b99f1838e5996caf47e9e43308392`, t1 = state id -> child `StateCommitted` t0 `0x5a22725590b0a51c923940223f7458512164b1113359a735e86e7f27f44791ee`, same t1, in the minting tx. Exit: burn on 137, then L1 `exit(bytes)` sel `0x3805550f` with a proof of the burn receipt. |
| Lookup | No source-hash API. Deposits: binary-search `lastStateId()` on a Polygon RPC, then filter the commit log. Exits: GET `https://proof-generator.polygon.technology/api/v1/matic/exit-payload/{burnHash}?eventSignature={t0}` returns the proof (W: 200), not the payout hash. |
| Release | Deposit: validators' state sync mints. Exit: any caller; the example forwarded the credit in the same tx - follow the forward. |
| Example (C) | 1:`0x50fe187ec17be3a00d257cf0acb53bb068162be051e8e34fc40ceb042db933cb` (2026-12-04 21:44:35, 0.5 ETH) -> 137:`0x7753fdda737c85576933a8b9267dff1f0947342ea4d9bbc5c63c0e76a2063828` (22:05:38), state id 3222283. An exit pair (USDT, forwarded in the exit tx) is in [native-audit]. Checked 2026-12-05. |

### 2.7 Circle CCTP - [cctp]

| Where | V2 on EVM chains incl. Ethereum (domain 0), Linea (11): TokenMessengerV2 `0x28b5a0e9C621a5BadaA536219b3a228C8168cf5d`, MessageTransmitterV2 `0x81D40F21F12A8F0E3252Bccb954D722d4c464B64`; Solana (5): `CCTPV2vPZJS2u2BBsUoscuikbYjnpFmbFsvVuJdgUMQe`, `CCTPV2Sm4AdWt5296sk4P66VBZ7bEhcARwFaaS9YPbeC`. Source: https://developers.circle.com/cctp/references/contract-addresses.md. |
|---|---|
| Deposit | `depositForBurn` sel `0x8e0250ee`; `DepositForBurn` t0 `0x0c8c1cbdc5190613ebd485511d4e2812cfa45eecb79d845893331fedad5130a5`. **The V2 nonce is zero on the source chain; Circle assigns it in the attestation**: source -> nonce is S, nonce -> destination is C (`MessageReceived` t0 `0xff48c13eda96b1cceacc6b9edeedc9e9db9d6226afbc30146b720c19d3addb1c`, t2 = nonce). V1 (historic) had a uint64 nonce on both chains: C. |
| Lookup | GET `https://iris-api.circle.com/v2/messages/{sourceDomain}?transactionHash={hash}` -> `eventNonce`, attestation and, when Circle forwards, the destination hash (W: 200 with the Solana signature; wrong domain 404; D needed a browser User-Agent). Otherwise scan the destination transmitter for the nonce. |
| Release | Anyone holding the attestation submits it. The message recipient may be an app: follow the USDC credit. On Solana the credit came from custody inventory, not a fresh mint. Fast or forwarded transfers deduct a fee on arrival. |
| Example | 1:`0x83f73b0538dd842817a12e31653c305ad59feaa525ba0a7d00b263f7cb1ee1c7` (2026-12-04 20:34:11, 10 USDC) -> SOL:`26M6wgT5SFnncujTPajEprpwn8c3zdWyn1b79yWDmqznpAX4aoixRkTq3yHP6kUhGMy6rVPT6LosL1VPv9ufbnmH` (20:51:49), nonce `0xf72618562de5538b0e57ade223735fe2d2e91e2a3b0acf7a401c67908e7dd6bb`; 9.805337 USDC to token account `FELcLsGpfkN9uauVdfG9yPTatyTkVoM8mbWbHXGhEKt7`, 0.194663 fee. Legs C, nonce assignment S. Checked 2026-12-05. |

### 2.8 LayerZero V2 OFT tokens and USDT0 - [oft-usdt0]

| Where | Every token has its own OFT or adapter per chain, addressed by endpoint id (EID). USDT0: Arbitrum `0x14E4A1B13bf7F943c8ff7C51fb60FA964A298D92` (30110), Plasma `0x02ca37966753bDdDf11216B73B16C1dE756A7CF9` (30383). **Legacy Mesh** (existing USDT, a separate peer set): Ethereum `0x1F748c76dE468e9D11bd340fA9D5CBADf315dFB0`, Tron `TFG4wBaDQ8sHWWP1ACeSGnoNR6RRzevLPt` (30420), Solana program `Fuww9mfc8ntAwxPUzFia7VJFAdvLppyZwhPJoXySZXf7` (30168). Sources: https://docs.usdt0.to/api/deployments; LayerZero-Labs/devtools `OFTCore.sol`. |
|---|---|
| Deposit | `send` sel `0xc7c7f5b3`; `OFTSent` t0 `0x85496b760a4b7f8d66384b9df21b381f5d1b1e79f229a47aaf4c232edc2fe59a`, t1 = GUID = keccak(nonce, srcEid, sender, dstEid, receiver) -> `OFTReceived` t0 `0xefed6d3500546b29533b128a29e3a94d70788727f0507505ac12eaf2e578fd9c`, same t1. Solana OFT: send `66fb14bb414b0c45`, receive `08b3786d2176bd50`. The topic does not name the token: read the emitter. |
| Lookup | GET `https://scan.layerzero-api.com/v1/messages/tx/{sourceHash}` -> `data[].destination.tx.txHash`; `/v1/messages/guid/{guid}` (https://docs.layerzero.network/v2/tools/layerzeroscan/api.md). Tron hashes take a `0x` prefix, Solana signatures base58. W: 200 with the destination for every hash below. |
| Release | The executor only submits; the destination OFT mints, or the adapter unlocks, to the recipient in the message. Amounts travel in shared decimals (dust stays behind). Composed calls, gas drops and retries of a failed receive (same GUID) are separate rows. |
| Examples (C) | USDT0 42161:`0x835c261823aa82071a8f22c924974b8f32ee2731613642016613d6136dcefd77` (2026-12-04 22:32:34, 1 USDT0) -> Plasma 9745:`0x37b618d28529408036637623afd6bc98405d179a8b22a32b56912dfa5fd493aa` (22:54:11), GUID `0x9e83d7c7a2f278ca3b28a86f4a09362e7fb6d0e4226529c0fc4fbebced7af8ad`. Legacy Mesh TRON:`2c60955f2c4a6145ac6155e07d8b3f1691345579e6f23795adc306b2eeb45420` -> SOL:`5VyHjagPkXTojTFHsurFvrWQWMozLqCGihQ4zqdY5wWPVGSBXKy6QB63XPiyJyyU6VrxTHBmyXDGRypPEoqz8zwY`, GUID `0x01727e3281665c3c1a5c35106c280e06f15b35ef70fec1bb882e2723fa23c2fe`, 779.097127 -> 778.863398 USDT. A generic OFT pair and a Solana -> Tron pair are in [oft-usdt0]. Checked 2026-12-05. |

### 2.9 Stargate (V2 and V1) - [stargate]

| Where | V2: Ethereum USDC pool `0xc026395860Db2d07ee33e05fE50ed7bD583189C7`, TokenMessaging `0x6d6620eFa72948C5f68A3C8646d58C00d3f4A980`; Arbitrum USDC pool `0xe8CDF27AcD73a434D661C84887215F7598e7d0d3`; Flare USDC OFT `0x77C71633C34C3784ede189d74223122422492a0f`. V1: Ethereum Router `0x8731d54E9D02c286767d56ac03e8037C07e01e98`. No Solana, Tron or Bitcoin route listed. Sources: https://stargateprotocol.gitbook.io/stargate/v2-developer-docs/technical-reference/mainnet-contracts and .../developers/contract-addresses/mainnet |
|---|---|
| Deposit | V2 `sendToken` sel `0xcbef2aa9`: OFT events and GUID as 2.8 ("taxi"). **Bus** mode: the rider's GUID can be empty; take the ticketId from TokenMessaging `BusRode` t0 `0x15955c5a4cc61b8fbb05301bce47fd31c0e6f935e1ab97fdac9b134c887bb074`, find the `BusDriven` whose ticket range holds it, then batch GUID + seat. V1: Router `swap` sel `0x9fbf10fc`; link = (legacy chain ids, both Bridges, nonce, payload hash); destination Pool `SwapRemote`. |
| Lookup | LayerZero Scan as 2.8; it indexes V1 too (W: 200 for both). The V1 `guid` it prints is S metadata. |
| Release | The destination Pool or OFT pays; the executor is not a recipient. V1 can pay a different asset than was deposited. |
| Examples (C) | V2 Flare 14:`0xd15993dfbb72c0a2332acc55d87a43c0232ef8e5aa09611442ff281a5f990db5` (2026-08-07 07:52:43; swap to USDC.e first, 6.832000 burned) -> 42161:`0x80a04facd8e968b7e5fb4ab5831afab685bbc27d4bf61c18aaf48e6ab2934497` (07:53:17), GUID `0x3566f5f55c65490e9c197c16220b7a8cd3c09d01a1c174ec5587b6e79f9a010b`, 6.827900 USDC to `0xc4f107089a02e5b3e52b99f73d19edb99e68dcc9`. A completed V1 pair (2025-03-08, USDC in, USDT out, nonce 184901) is in [stargate]. Checked 2026-12-05. |

### 2.10 Wormhole Portal (Wrapped Token Transfers) - [portal]

| Where | Wormhole chain ids (Solana 1, Base 30). Solana token bridge `wormDTUJ6AWPNvk59vGQbDvGJmqbDTdgWgAqcLBCgUb`, core `worm2ZoG2kUd4vFXhvjh93UUH596ayRfgQ2MgjNMTth`; Base token bridge `0x8d2de8d2f73F1F4cAB472AC9A881C9b123C79627`. Source: wormhole-foundation/wormhole-sdk-ts @9008e5cd `core/base/src/constants/contracts/tokenBridge.ts`. |
|---|---|
| Deposit | EVM `transferTokens` sel `0x0f5287b0`, core `LogMessagePublished` t0 `0x6eb224fb001ed210e379b335e35efe88672a8ce935d981a6896b27ffdf52a3b2`. Solana: token-bridge instruction 05 TransferNative / 04 TransferWrapped, sequence in the log. Link = VAA tuple (emitter chain, 32-byte emitter, sequence) -> `completeTransfer` sel `0xc6878519`, `TransferRedeemed(uint16,bytes32,uint64)` t0 `0xcaf280c8cfeba144da67230d9b009c8f868a75bac9a528fa0474be1ba317c169`, all three indexed. |
| Lookup | GET `https://api.wormholescan.io/api/v1/operations?txHash={sourceHash}` -> `targetChain.transaction.txHash` (W: 200). Without it: `eth_getLogs` on the destination token bridge with the three topics. |
| Release | A signed VAA is an observation until redeemed, by any relayer. Lock/mint or burn/unlock depends on token origin; amounts are cut to 8 decimals. The VAA recipient can be a router that swaps on arrival; Wormholescan showed only the router mint, so read the receipt for the final holder. |
| Example (C) | SOL:`3uAQtcnAypuufzyRVvnysDU7wAJQDEgbpNYxDTxxMr5ycz7JBvKFiFzq4BuuN9KyX32J3QQ6JbJYGVRvMETPRb88` (2026-12-04 23:48:54, 203.044203 tokens locked) -> 8453:`0xf54a1c7af5dbf9f84540c061e5f2bff3d77c8899cb4a5e1e180d80eaf0a11514` (23:49:00), tuple `1/ec7372995d5cc8732397fb0ad35c0121e0eaa90d26f828a534cab54391b3a4f5/1448908`; arrival swap, 0.003373430631160432 WETH to `0x9568a788e04b2e35383c284bf3d748483d77db44`. Checked 2026-12-05. |

### 2.11 Mayan (Swift, MCTP, Wormhole Swap) - [mayan]

| Where | Solana, Sui and 11 EVM chains incl. Ethereum, Base, Arbitrum; no Tron or Bitcoin. Swift v2: Solana `mayan34VedncxdK2XobtvWFDXQASUTBXhUVzt2kKgny`, EVM `0x40fFE85A28DC9993541449464d7529a922142960`; fill contract used on Base `0xD78D199f8C402e7B5Cc2abE278dF0412400a3BAe`. Source: https://docs.mayan.finance/resources/chains-contracts |
|---|---|
| Deposit | Swift: Solana `init_order` discriminator `204c290c27a284db`; link = order hash (keccak of the 272-byte order) -> EVM fulfill sel `0x19535a54`, fill event t0 `0x6ec9b1b5a9f54d929394f18dac4ba1b1cc79823f2266c2d09cab8a3b4700b40b` (hash = first data word). MCTP lanes link by the CCTP nonce (2.7), Wormhole Swap by the VAA tuple (2.10). |
| Lookup | GET `https://explorer-api.mayan.finance/v3/swap/trx/{sourceHash}` -> `fulfillTxHash` (W: 200). |
| Release | A solver pays the beneficiary from its own inventory through the fill contract, sometimes after a swap inside the fill; its later unlock on the source chain is reimbursement. Unfilled orders refund on the source after the deadline. |
| Example (C) | SOL:`2Dd63DLobkG2RpGFPHjQeeVAL5un9Tw22Q9GLyg1r7v3ew34xEmGyVxoF1RDvoLDjB5bav4pw486226NtCVb2Yos` (2026-12-05 00:44:07, 17.239578 USDC) -> 8453:`0x01269248ed470b05d4b8a8cb8f25705b71222cbff16a3eeed4329bd463d62034` (00:44:12, 17.214056 USDC), order hash `0x17d99277d3d3f00a49e0a36ee79517f55ff2dcd96dd2c0b10fbd10982d8e2f2f`. Checked 2026-12-05. |

### 2.12 Axelar (GMP and Interchain Token Service) - [axelar-squid]

| Where | EVM chains plus the hub `axelar-dojo-1`. Base and Arbitrum: Gateway `0xe432150cce91c13a887f7D836923d5597adD8E31`, ITS `0xB5FB4BE02232B1bBA4dC8f81dc24C26980dE9e3C`. Source: axelarnetwork/axelar-contract-deployments @69d8f0bc `axelar-chains-config/info/mainnet.json`. |
|---|---|
| Deposit | Gateway `ContractCall` t0 `0x30ae6cc78c27e651745bf2ad08a11de83910ac1e347a52f7ac898c0fbef94dae`. Link = message id `{sourceTxHash}-{logIndex}`; ITS routes through the hub, which issues a second id `{hubTxHash}-{n}`. Destination `ContractCallExecuted(bytes32)` t0 `0x91057b069763121972ce22b18b2f319b1520dd4c72f1f94a6395e81ceaf63f41`. |
| Lookup | POST `https://api.axelarscan.io/gmp/searchGMP` body `{"txHash":"{source}"}` -> `message_id`, `callback.id`; then `{"messageId":"{callback.id}"}` -> destination hash (W: both 200; the first call alone did not return the destination). |
| Release | A relayer executes; approval and gas payment are not delivery; the gas refund is its own leg; ITS credits the payload address, which may be a swap router. |
| Example (C) | 8453:`0xc11b5ae531aa67cb193f4b556174c2ecc2dc3cee7c8f4d7324eb08e07d880aa3` -> hub `4D68451E3F48047AE44F6BBD4667E9F8E7885C6D916939B0B054763CF54DD5D7` -> 42161:`0x6bc65a39eaaf88a8838913b33f570481ca9f38b81dddd6059e4a812a63f8fac2` (2026-12-05 00:44:08); ids `...-22` and `...-8000227`; 15 USDC swapped before the bridge, 14.852792 USDT0 after an arrival swap. Checked 2026-12-05. |

### 2.13 Squid (Coral intent orders) - [axelar-squid]

| Where | Spoke `0xdf4ffda22270c12d0b5b3788f1669d709476111e` on Arbitrum and Base (verified on sourcify.dev). Squid's GMP routes run over Axelar (2.12). Docs: https://docs.squidrouter.com/api-and-sdk-integration/sdk/get-route-status |
|---|---|
| Deposit | `OrderCreated` t0 `0x181de28643611afcf1cb4c095a1ef99c157e78437294f478c978e4a56e1ca77e`, t1 = orderHash -> destination `OrderFilled` t0 `0x6955fd9b2a7639a9baac024897cad7007b45ffa74cbfe9582d58401ff6b977b7`, same t1. |
| Lookup | GET `https://v2.api.squidrouter.com/v2/status?transactionId={hash}&fromChainId={id}&toChainId={id}` needs header `x-integrator-id` (W: 400 without it). Keyless: `eth_getLogs` on the destination Spoke for `[OrderFilled, orderHash]` up to order expiry (C). |
| Release | A filler pays from its own inventory; its settlement is a separate branch (not verified). Unfilled orders refund on the source. |
| Example (C) | 42161:`0x7591aa38d646ac26b57f7235836cb7e7b63a32534bdd2e5dcecf06136744a94d` (2025-05-23 17:43:43, 1 USDC) -> 8453:`0x4579e4df67994f4b1790d51c1586cbe79048dafd9c69467de1ecc887b4a25186` (17:43:45, 0.998560 USDC paid by the filler), orderHash `0xd4621c59af8470eff9828385be17847b2194137fb865c2b89180ea970e9dcfd5`. Checked 2026-12-05 (W: receipts only). |

### 2.14 Chainlink CCIP - [ccip]

| Where | Per lane and version: https://docs.chain.link/ccip/directory/mainnet. Ethereum Router `0x80226fc0Ee2b096224EeAc085Bb9a8cba1146f7D`; Ethereum->Avalanche OnRamp `0xc3423F3FB30857D9C14717b119884b1B63d250b7`, OffRamp `0x65D04D8dA1405b50d3508aaF94e1B6F5f1A3895C`; Solana router `Ccip842gzYHhvdDkSyi2YVCoAWPbYJoApMFzSxQroE9C`. |
|---|---|
| Deposit | Router `ccipSend` (the user's tx often targets an app). OnRamp `CCIPMessageSent` t0 `0x371bc2ff0a006f4ef863b1d27a065d4e9f938b6d883eb154572b4aea593b32cc`, t3 = messageId -> OffRamp `ExecutionStateChanged` (2.0, five fields) t0 `0x8c324ce1367b83031769f6a813e3bb4c117aba2185789d66b98b791405be6df2`, state 2 = success. Older lanes emit `CCIPSendRequested` and a seven-field event. |
| Lookup | GET `https://api.ccip.chain.link/v2/messages?sourceTransactionHash={hash}` -> messageId; `/v2/messages/{messageId}` -> `receiptTransactionHash` (W: both 200). |
| Release | The executor pays gas only. The pool mints or releases to `receiver`, often an app that forwards in the same tx. USDC rides CCTP V2 inside CCIP: a second zero-principal join (S-assigned nonce), not a second asset edge. |
| Example (C) | 1:`0xddb0131af36fed3019630e07af58144f661277e64c78ba6f69442ac38af35647` (2026-12-05 00:05:23) -> 43114:`0x5a93c691cde6b52bcd10f607ca29846346e08dcbf18cbd3314c6efcd2983361b` (00:23:21), messageId `0xf6860896fda9d17bb49152dddbf091a8ec53e4c8e4dc74e944efc056754373f0`; 4,008.415684 USDC minted to app `0xa916775778c109a96c65b2b639e60425ceacabe5`, forwarded in the same tx to `0xbef355504e7076ee0f56b527216907a6832b20e5`. An Ethereum -> Solana pair in [ccip] is S-paired with a C credit. Checked 2026-12-05. |

### 2.15 Hyperlane (Mailbox and Warp Routes) - [hyperlane]

| Where | Mailboxes: Base `0xeA87ae93Fa0019a82A727bfd3eBd1cFCa8f64f1D`, Solana (domain 1399811149) `E588QtVUvresuXq2KoNEwAmoifCzYGpRBdHByN9KQMbi`, Tron (728126428) `0x6d5BeE57A58E282150c236ed8985550492a69788`. Warp routes are per token: TRUMP Solana `21tAY4poz2VXvghqdSQpn9j7gYravQmGpuQi8pHPx9DS`, Base `0x53c0499e7E4aBD3e7994ca161523FD50A12Bb8C8`. Sources: https://docs.hyperlane.xyz/docs/reference/addresses/deployments/mailbox.md; hyperlane-xyz/hyperlane-registry `deployments/warp_routes`. |
|---|---|
| Deposit | `transferRemote(uint32,bytes32,uint256)` sel `0x81b4e8b4`; Mailbox `DispatchId(bytes32)` t0 `0x788dbc1b7152732178210e7f4d9d010ef016f9eafbe66786bd7169f56e0c353a`. Link = message id = keccak(message bytes) -> `ProcessId(bytes32)` t0 `0x1cae38cdd3d3919489272725a5ae62a4f48b2989b0dae843d3c279fee18073a9`. |
| Lookup | POST `https://explorer-api.hyperlane.xyz/graphql`, query `message_view(where:{origin_tx_hash:{_eq:"\\x{hex}"}})` with fields `msg_id is_delivered destination_tx_hash` (a Solana signature as the hex of its 64 bytes). W: 200, delivered, Base hash returned. Else filter `ProcessId` on the destination Mailbox. |
| Release | A relayer calls `process`; the Warp route mints or unlocks to the recipient in the message body, scaled for decimals. A Mailbox message without a Warp route carries no value (a Tron -> Base case in [hyperlane]). One ticker can have several unrelated routes. |
| Example (C) | SOL:`3iCGkKBP8x4yVQVguhCfgo8yc4VhKPZHbMoBGw5n3MGPwu3Ljz51mt3rShZEtDgZwP9YVim9WDFLUNXEXFXK52yu` (2026-10-30 11:41:35, 1.916 TRUMP locked) -> 8453:`0x8688dfaddc87b7e3e6f4d924c54b474573161a2ecce1c7443b943b605ceab314` (11:41:55, 1.916 minted), id `0x7453f6447473b92c9f4ffdff5acb086e930b01803713632f7f607ab8de3c9edf`. Reverse (Base -> Solana) in [hyperlane]. Checked 2026-12-05. |

### 2.16 deBridge DLN - [dln]

| Where | EVM DlnSource `0xeF4fB24aD0916217251F553c0596F8Edc630EB66`, DlnDestination `0xE7351Fd770A37282b91D153Ee690B63579D6dd7f`; Solana `src5qyZHqTqecJV4aY6Cb6zDZLMDzrDKKezs22MPHr4` / `dst5MGcFPoBeREFAA5E3tU5ij8m5uVYwkzkSAbsLbNo`; Tron `TX2Ut1reF59i2WPzsYVoMfA25EkUkavnd5` / `TXCbCdoHjg28g36X5jnWTP88mRzx54RqXp` (listed, not exercised). Source: https://docs.debridge.com/dln-details/overview/deployed-contracts.md |
|---|---|
| Deposit | sel `0xb9303701`; `CreatedOrder` t0 `0xfc8703fd57380f9dd234a89dce51333782d49c5902f307b02f03e014d18fe471`; the orderId is in **data**, not indexed. Destination: EVM `FulfilledOrder`, Solana `fulfill_order` (`3dd627f841d49924`). |
| Lookup | GET `https://dln-api.debridge.finance/api/Transaction/{sourceHash}/orderIds`, then `/api/Orders/{orderId}` -> `fulfilledDstEventMetadata.transactionHash` (W: both 200). |
| Release | A taker pays the receiver from its own funds and is repaid later on the source chain by a batched unlock: a separate branch. Cancellation refunds on the source. |
| Example (C) | 8453:`0x18ecc749dd8ea9c5afe7cb8669e242c68453af91d562ac8ccd62f7964a6e6c91` (2026-05-28 19:38:21, 29.988058 USDC) -> SOL:`5Vh2epJxR5nCJgEhpytiB6CFdsKFE5dh9bckyZEjJEqKaQZDssj3nkmPneX5uCUqD3CMP855GuUEWgE8fn5SiLtL` (19:38:25, 28.923631 USDC to owner `CEVC4Musafa8YjD2NHAR3uThcoG7rkprN6oD4k5HeyYb`), orderId `0x3fc44c17d5d313147d8b8cc08564de53fab5c2bdd563aa38ad40f62a47ccb61f`. Checked 2026-12-05. |

### 2.17 Relay - [relay]

| Where | Registry: GET `https://api.relay.link/chains`. EVM depository `0x4cd00e387622c35bddb9b4c962c136462338bc31`; Solana program `99vQwtBwYtrqqD9YSXbdum3KBdxPAVxYTaQ3cfnJSrN2`; Tron `TXtEs6t2oUWQsNos7m68gbHdE9Q5n6x2oN` and Bitcoin `bc1qzmtn0q92ayejt2hpffvlktcpmyy7vvsd06sefu` are listed, no executed lane found. |
|---|---|
| Deposit | `depositNative(address,bytes32)` sel `0x49290c1c`, `depositErc20(address,address,uint256,bytes32)` `0xe8017952`; `RelayErc20Deposit` t0 `0x49fed1d0b752ce30eee63c7a81133f3363b532fec5d4d7dd1ccfd005de4555e1`; Solana deposit `0b9c60da27a3b413`. Link = 32-byte orderId, repeated as the calldata (suffix) of the solver's payout. Older flow: a transfer to the solver with the requestId as calldata. |
| Lookup | GET `https://api.relay.link/intents/status/v3?requestId={requestId}` (W: 200 `success`, both hashes) takes the **requestId, not the orderId**; `/requests/v3?depositTxHash={hash}&originChainId={id}` needs `x-api-key` (W: 400). |
| Release | A solver EOA pays by ordinary transfer; nothing on the destination verifies the tag, so the join is **S supported by a C tag match**. Depository withdrawals are solver reimbursement; refunds come from the solver on the origin. |
| Example | SOL:`3VULtGDtuR43c3zfGC1hXCa9a6KDmoFf7mpiDJengTQcYFEvnZS3XZMWK3oUHzWX5iA4MMpEcJCD6Y8gUdMEe4EP` (2026-12-05 00:51:24, 500.393807 USDC) -> HyperEVM 999:`0xb64cc54c37c15a7a584c946d029e066543bec1cdca3cfb8c0d4ce1bec05a4da7` (00:51:25, 500.216661 USDC), orderId `0x7bfdfca2e34f0d4f555be4944ac22977ef3cc9c0260ed0174033236350492b8c`, paired by LI.FI status (2.30). The status route was tested with requestId `0x20538510fd9eab7a90c3e54418f8f477bfef24d83c11955a8ca835e6154b59d3` (Base -> BNB). Checked 2026-12-05. |

### 2.18 Synapse (RFQ FastBridge) - [synapse]

| Where | FastBridge V1 `0x5523D3c98809DdDB82C686E152F5C58B1B0fB59E` on Ethereum, Arbitrum, Base, OP, Scroll, BNB. Sources: https://docs.synapseprotocol.com/docs/Contracts/RFQ; synapsecns/sanguine @7c812628 `packages/contracts-rfq`. **V2 addresses unknown** (the docs print a placeholder); legacy SynapseBridge and Synapse CCTP: no completed pair found. |
|---|---|
| Deposit | `bridge` sel `0x45851694`; `BridgeRequested` t0 `0x120ea0364f36cdac7983bcfdd55270ca09d7f9b314a2ebc425a3b01ab1d6403a`, t1 = transactionId = keccak(request) -> `BridgeRelayed` t0 `0xf8ae392d784b1ea5e8881bfa586d81abf07ef4f1e2fc75f7fe51c90f05199a5c`, same t1, t3 = recipient. Origin-side `BridgeProofProvided` carries the destination tx hash; refunds emit `BridgeDepositRefunded`. |
| Lookup | GET `https://api.synapseprotocol.com/transaction-id/{sourceHash}` (W: 200 with relay, proof, claim). An unknown hash also answers 200 ("Transaction not found"). |
| Release | The relayer pays the recipient directly (ERC-20 transfer; native by internal call, no log); proof and claim then repay the relayer on the origin. No partial fills; refund only on the origin after the deadline. |
| Example (C) | 42161:`0xc645658589190fd9a42c957fc607796876f116319c8fadfc6e5f23c3f0b39723` (2025-11-06 12:41:16, 26 USDC) -> 1:`0x7779e53bab419d22fc51f64971f5f810632d89832491076d1d14adfe408834af` (12:42:23, 25.792186 USDC paid by the relayer), transactionId `0x3c1fcc3fe52afe53962a1b65303259092a5aa8c8ed6bba5b6d41f2ffa6119147`. Checked 2026-12-05. |

### 2.19 Hop - [hop]

| Where | One bridge per token per chain (Ethereum, Gnosis, Polygon, OP, Arbitrum, Base, Linea ...). ETH bridge: Polygon `0xb98454270065A31D71Bf635F6F7Ee6A518dFb849`, Base `0x3666f603Cc164936C1b87e207F36BEBa4AC5f18a`. Source: hop-protocol/hop @3ae90bad `packages/sdk/src/addresses/mainnet.ts`. |
|---|---|
| Deposit | `swapAndSend` sel `0xeea0d7b2`; `TransferSent` t0 `0xe35dddd4ea75d7e9b3fe93af4f4e40e778c3da4074c9d93e7c6536f1e803c1eb`, t1 = transferId -> `WithdrawalBonded` t0 `0x0c3d250c7831051e78aa6a56679e590374c7c424415ffe4aa474491def2fe705`, same t1. |
| Lookup | Documented `https://api.hop.exchange/v1/transfer-status?network=mainnet&transactionHash={hash}` and `https://explorer-api.hop.exchange/v1/transfers?transferId={id}`: HTTP 530 in D and at W. Use `eth_getLogs` on the destination bridge with `topics:[null, transferId]` (C). |
| Release | A bonder fronts the payout (hToken, AMM swap, unwrap) and keeps a fee; later root settlement repays the bonder and is not a second user credit. |
| Example (C) | 137:`0xcdc8c0b3118c9ac3869cef1f67f3b644fa9fe1a545838592490d4b945e7f639e` (2025-02-18 01:34:14) -> 8453:`0xb1540659434f594b6b8aa692ca7f09780ed6258a36bb7c25d641df802e86701d` (01:37:11), transferId `0x68ff43c42d6943b97f0fc8e4dc7814f1055c8c44516ab138d2b5a4449ec32166`; 0.723708572284408028 ETH by internal call (attribution of that balance change to the transfer: H). Checked 2026-12-05. |

### 2.20 Celer cBridge - [cbridge]

| Where | Liquidity bridge: Ethereum `0x5427FEFA711Eff984124bFBB1AB6fbf5E3DA1820`, BNB `0xdd90E5E87A2081Dcf0391920868eBc2FFB81a1aF`; canonical-token vaults and peg bridges are separate contracts. Source: celer-network/cBridge-docs-gh `reference/contract-addresses.md`; ABI celer-network/sgn-v2-contracts @dd60f956. |
|---|---|
| Deposit | `send` sel `0xa5977fbb`; `Send` t0 `0x89d8051e597ab4178a863a5190407b98abfeff406aa8db90c59af76612e58f01` (transferId) -> destination `Relay` t0 `0x79fa08de5149d912dce8e5e8da7a7c17ccdf23dd5d3bfe196802e6eb86347c7c`, whose **srcTransferId** equals it (the destination's own transferId differs). Pegged: `Deposited` -> `Mint`, `Burn` -> `Withdrawn`, joined by `refId`. |
| Lookup | GET `https://api.celerscan.com/scan/searchByTxHash?tx={sourceHash}` (W: 200, destination returned). POST `https://cbridge-prod2.celer.app/v2/getTransferStatus` body `{"transfer_id":"{64 hex}"}` takes the transferId only (W: 200, status 5). |
| Release | Anyone submits the validator-signed relay; the pool pays the receiver. Large transfers can be delayed; a refund must be requested and executed on the source (none worked). |
| Example (C) | 1:`0x687b414616e33c8f7773a406c534017b4ebb603876479055eb1ac29d7b193e8a` (2026-12-04 05:59:11, 10 USDT) -> 56:`0x99e83f6e542b5b886fe1a17267dd9f7cea6c2e8d60a8c5198708f95401462827` (06:02:32), transferId `0x79026430a8b32deb708fcca4e4d854edc2e0af49b4e9aa4f9548e8ff1c1acf06`. Checked 2026-12-05. |

### 2.21 Orbiter and direct maker bridges - [orbiter]

| Where | OPool `0x68b5a1c02dea0958388eee5361f021018bd8dbe7` (Ethereum, HPP; verified on both explorers); RouterV3 Ethereum `0xc741900276cd598060b0fe6594fbe977392928f4`; maker EOAs e.g. `0x80C67432656d59144cEFf962E8fAF8926599bCF8`. Sources: https://docs.orbiter.finance/developer/smart-contract/opool.md, .../faq/maker-addresses.md |
|---|---|
| Deposit | (a) **OPool**: `inbox` sel `0xf23b971c`, `Inbox` t0 `0x2b949f65b3c31db2d422b7946dd04ba24c90ce95fe272b92dfd6b3a89742f658`; destination `Outbox` t0 `0x94a52be301a8d5e17bb003f96e429ff5b1c6e1838e0e8adf2b00dcab2d726d41` whose data **is the source tx hash**. (b) **RouterV3**: sel `0x29723511`, `0xf9c028ec`. (c) **Direct maker**: a plain transfer to the maker EOA, no event; the last four amount digits (e.g. 9007) code the destination, not the transfer. |
| Lookup | Documented GET `https://api.orbiter.finance/transaction/{sourceHash}`: refused before any HTTP answer in D and at W - **untested**. OPool on chain: Blockscout `module=logs&action=getLogs` on the pool with the Outbox t0 in the source-time window, compare data to the source hash (W: 200, match). |
| Release | The maker pays from its own balance. OPool's reference is written by the maker: C for "the maker recorded this pairing", not a consensus proof. Direct maker: no reference; pairing is H (section 3). |
| Example (C) | HPP 190415:`0x2651fd6b8de8a152f4720f27236bd9abe9839300beaae7563530878e044881c2` (2026-06-10 10:17:19, 29,757.18387063 HPP + 40 fee) -> 1:`0xc6d0e559cc2a748de8bdb55c30e7a370523931015d05f8038f8862054a1f3460` (10:18:11, 29,754.208152242937 HPP to `0xdaa1a2d111ca1f30d6af175e3fbd978c3e76fc58`). Checked 2026-12-05. |

### 2.22 Owlto (maker bridge) - [owlto]

| Where | Bridge-Core: Base `0xB5CeDAF172425BdeA4c186f6fCF30b367273DA19`, Linea `0xF40448F38d99A2Db70de37416B22B4338A1c2Ad7` (verified on Sourcify), Soneium `0x0896cc10F7fa09127eE6060AD56D34D2d80306a4`; EVM maker `0x74F665BE90ffcd9ce9dcA68cB5875570B711CEca`. Source: https://docs.owlto.finance/basics/smart-contracts-and-maker.md (S). |
|---|---|
| Deposit | `deposit(string,address,address,uint256,uint256,uint256)` sel `0xfc180638`; `Deposit` t0 `0x5a62eae4bbcf3c383f506c8fbc0ffb6b54738018ddd42a887d202d95e5f01247` (t1 user, t3 maker; target as ASCII). Funds go to the maker in the same tx. **No transfer id on either chain**; plain payments to a maker EOA also occur. |
| Lookup | POST `https://owlto.finance/api/bridge_api/v1/get_receipt` body `{"from_chain_hash":"{sourceHash}"}` -> `to_chain_hash` (W: 200, code 0). 907 = not found, 908 = processing. |
| Release | The maker EOA sends an ordinary transfer, no log. Join S over two C legs; the fee split is H. |
| Example (S join) | Soneium 1868:`0x709217852f0c5cb3cbccb332fe62d4085e6bbd7c6d956cf4f0a8f0c0e6bf03a7` (2026-02-10 16:53:11, 0.0010855547 ETH) -> 8453:`0x721a70890fbe4d31ec9d934f63d66db8da0e4d72d794425751e7d2683d1cb24f` (16:53:19, 0.0005855547 ETH to `0x38b3fe6738a2178b034028a1ce0f79045b7fdde2`). Checked 2026-12-05. |

### 2.23 THORChain - [thorchain]

| Where | Vaults rotate: live list `https://gateway.liquify.com/chain/thorchain_api/thorchain/inbound_addresses`; resolve the vault at the observation height. Ethereum router `0xD37BbE5744D730a1d98d8DC97c42F0Ca46aD7146` (verified on eth.blockscout.com). Solana and Tron are in the registry; no exercised lane. |
|---|---|
| Deposit | BTC: payment to the vault plus an OP_RETURN memo (`=:<asset>:<destination>...`). EVM: `depositWithExpiry` sel `0x44bc937b`. Link = the **inbound tx id**, repeated in the outbound memo `OUT:<TXID>` (refunds `REFUND:<TXID>`): `transferOut` sel `0x574da717`, `TransferOut` t0 `0xa9cd03aa3c1b4515114539cd53d22085129d495cb9e9f9af77864526240f1bf7`; on Bitcoin, the payout's OP_RETURN. |
| Lookup | GET `https://gateway.liquify.com/chain/thorchain_midgard/v2/actions?txid={TXID uppercase}` -> `actions[].out[].txID`; `.../thorchain_api/thorchain/tx/status/{TXID}` (W: both 200). |
| Release | A validator-signed vault pays through the router. A `TransferOut` log can coexist with a bounced ETH payment: require the internal transfer. Streaming swaps may pay in several outbounds; failures refund on the source chain; affiliate fees are separate legs. |
| Example (C) | BTC:`3dd77dfda9ec334fbee45ab0b4cbd379960b9edd1d143e74be58a65a1aebb10a` (2026-12-04 22:29:30, 568,981 sats, vout 0, to vault `bc1qjkmshg5uld03h0ys32f6h2v2x5f0d25r0cl6sg`) -> 1:`0x591286acee8717a35fb1b1068a3fbb669643cab1105b878927b85c73c6143620` (2026-12-05 00:06:11, 0.18627159 ETH to `0x95725270c695c3f14c8f1480c9adc245b869ce4f`), memo `OUT:3DD77DFD...B10A` in the log. Checked 2026-12-05. |

### 2.24 Maya Protocol - [maya]

| Where | Same design as 2.23, separate network: `https://mayanode.mayachain.info/mayachain/inbound_addresses`. Ethereum router `0xe3985E6b61b814F7Cdb188766562ba71b446B46d`. |
|---|---|
| Deposit | As 2.23 (same selectors and topic; distinguish by router address). |
| Lookup | GET `https://midgard.mayachain.info/v2/actions?txid={TXID}`; `https://mayanode.mayachain.info/mayachain/tx/details/{TXID}` (W: both 200). |
| Release | As 2.23. A streaming case in [maya] swapped 54,255,279 of 100,000,000 sats and refunded 45,739,584: partial fill and refund are separate outbounds under one inbound id. |
| Example (C) | BTC:`8d1c87ae84de0e17a718ef0d9b79e318cd3359204d56b1fd7c5e7d626e239a93` (2026-12-05 00:29:29, 157,477 sats to vault `bc1q3vzsznvqjsdlrdplfd2q4x5eqjy0jt30f5y4qz`) -> 1:`0xb1d467f7550b18c76763f771f5c6e8e06546110e3df4acbf8443e57e78e4a8a5` (00:40:23, 0.04991273 ETH to the memo recipient), memo `OUT:8D1C87AE...9A93`. Checked 2026-12-05. |

### 2.25 Chainflip (native BTC out) - [chainflip]

| Where | Ethereum Vault `0xF5e10380213880111522dd0efD3dbb45b9f62Bcc`; Tron Vault `TEcDijvKSXcfWT7S6rd44H5vNgufm7Y4XC`; Solana Vault program `AusZPVXPoUM8QJJ2SL4KwvRGCQ22cDg6Y4rg7EvFrxi7`; Bitcoin: a rotating Taproot vault plus per-swap deposit channels. Source: https://docs.chainflip.io/protocol/supported-chains-assets/mainnet-addresses. Only Ethereum -> BTC exercised. |
|---|---|
| Deposit | Vault swap: `xSwapNative` sel `0xdd687345`, `SwapNative` t0 `0x6757034e841d88190e95fa8a7570ce6cb721257474400c3282ec536eab810540`. Deposit channel: an ordinary transfer to a one-off address, swept later. No id on the source chain: (chain, tx) -> State Chain swap request id -> egress -> broadcast. |
| Lookup | POST `https://explorer-service-processor.chainflip.io/graphql`, query `allTransactionRefs(filter:{ref:{equalTo:"{hash}"}}){nodes{swapRequestBySwapRequestId{nativeId}}}`, then the request's egress (W: 200, ids returned). |
| Release | The vault pays; BTC payouts are **batched** with other swaps plus change: pick the output by exact script and sats, never by position. Refunds go to the refund address set in the request. Join S (indexer), legs C, change H. |
| Examples | A: 1:`0x304a74ce9f1a8099e845068b982a25ef5e043e9b6a398181aaffd3f2b974dcb3` (2026-10-31 22:20:59) -> request 1996159 -> BTC:`2eae88b73225f706b93110144386e0927784ee71565b142e7f4ff7e9fd4d7d00` vout 0 (22:24:19, 87,987 sats). B (channel): 1:`0x877bd4cf02f7bb36b16b60f82a86ea583da43f9e9fbf0236a0e8e3e2b9e9385a` (0.04 ETH) -> request 1995608 -> BTC:`17ba741df1b47d87d0c432b160e7df312559c2a3b52a488e1ec6850aed4fa130` vout 1 (114,700 sats; vout 0 pays another request). Checked 2026-12-05. |

### 2.26 Meson - [meson], [fee-sample]

| Where | Registry: GET `https://relayer.meson.fi/api/v1/list` (19 networks). All EVM `0x25aB3Efd52e6470681CE037cD546Dc60726948D3`; Tron `TKWqpzNucNNBMpfaE47F8CLhA8vzfNndH4`; Solana `FR1SDyLUj7PrMbtkUCkDrBymk5eWrRmr3UvWFb5Kjbmd`; Bitcoin `bc1qu4kt6vjzwsrvk46dlnk5q7vy4gk3reafff75su` (not exercised). ABI: npm `mesonfi-contract-abis@1.14.0`; docs https://docs.meson.fi/protocol/meson/process |
|---|---|
| Deposit | `postSwap` sel `0xc5d7ca00`, `directExecuteSwap` `0xc8173c44`; `SwapExecuted` t0 `0x8d92c805c252261fcfff21ee60740eb8a38922469a7e6ee396976d57c22fc1c9`, t1 = **encodedSwap** (32 bytes: amount, fee, expiry, out chain/token, in chain/token) -> destination `SwapReleased` t0 `0xfa628b578e095243f0544bfad9255f49d79d03a5bbf6c85875d05a215e247ad2`, same t1. swapId = keccak(encodedSwap ++ initiator). |
| Lookup | GET `https://explorer.meson.fi/api/v1/swap/{encodedSwap or swapId}` (W: 200, release hash). A tx hash is not accepted (W: 400). |
| Release | Paid from the contract's LP pool by whoever submits the signed release; the recipient is fixed at signing and can differ from the depositor; no partial fills; an unreleased swap is cancelled on the source. |
| Example (C) | TRON:`23f25d470a37ad4c4e9233026f64a604e38175444472223b6abf93013cd8eb7e` (2026-12-04 12:06:15, 367.377999 USDT) -> 42161:`0x7e7e8a3ed7ac9f43ed3df87a30e2ae58b13e5fed283e775fbaec3679ecd5dccd` (12:06:28, 364.857999 USDT0, recipient differs), encodedSwap `0x010015e5be4f800000000000bf4337b500001ed2a0006b12c1c423290200c302`. To Solana: TRON:`aa5e3b6ea33aa3e8b1a3c33f6efb48b39d05c9fbb24c25c530ed0955accc8209` (2026-12-03 06:39:21, 100 USDT) -> SOL:`2ZrpkC4v3K5oppeSjeMyiC5cNFTatgJGmVopAVTQ119YxgfGYPAtsDvBtPbD2YqcowagCzJCDYXb3yGWaBXs1kAB` (06:39:26, 97.6 USDT). Checked 2026-12-05. |

### 2.27 Rhino.fi - [rhino]

| Where | Registry: GET `https://api.rhino.fi/bridge/configs`; https://docs.rhino.fi/general/contract-addresses.md. OP `0x0bca65bf4b4c8803d2f0b49353ed57caaf3d66dc`, Base `0x2f59e9086ec8130e21bd052065a9e6b2497bb102`, Tron `TT3kgJohTQJNKDUWwTxtRDMHNNWNvNG3i4`, Solana `FCW1uBM3pZ7fQWvEL9sxTe4fNiH41bu9DWX4ErTZ6aMq`; Bitcoin by per-user deposit address. |
|---|---|
| Deposit | `depositWithId` sel `0x2700bbaf`, `depositNativeWithId` `0xf9068677`; `BridgedDepositWithId` t0 `0x1655dc426ee0145d9436d28cfb463fb0e0717ae145566e5e534da64b735e49f3` with a 96-bit commitmentId - on the **deposit only**. Payout `BridgedWithdrawal` t0 `0xe4f4f1fb3534fe80225d336f6e5a73007dc992e5f6740152bf13ed2a08f3851a` carried an empty id in every payout log scanned. |
| Lookup | GET `https://api.rhino.fi/bridge/history/bridge/by-deposit-hash/{hash}`: 401 "jwt must be provided" (D, W). **No public link.** |
| Release | An operator calls the pool, which pays the recipient (who may differ from the depositor); refunds are service-side. |
| Example (H join) | 10:`0x7ac410d8fa5a900e45714e6c793639b0b9df9cacb00570ac599133da066caeba` (2026-06-11 14:51:29, 0.00113520 ETH, commitment `6a2acb67b047a215a8920745`) -> 8453:`0xda1f42a01209061662a33f83be19fe131ce97c94e861c013a842de59b6e3493d` (14:51:59, 0.00112836 ETH, same address). Legs C; pairing H: nine other payouts on 11 networks fall in the same 0-180 s window, and the same address received another payout 24 s before the deposit. Checked 2026-12-05. |

### 2.28 Allbridge Core and Classic - [allbridge]

| Where | Core: Ethereum bridge `0x609c690e8F7D68a59885c9132e812eEbDaAf0c9e`, OFT lane `0xeC455fFC19811e573eb5700a1bDff6ee1C47AB7B`, Tron `TAuErcuAtU6BPt6YwL51JZ4RpDCPQASCU2`, Solana `BrdgN2RPzEMWF96ZbnnJaUtQDQx7VRXYaHHbYCBvceWB` (https://docs-core.allbridge.io/product/allbridge-core-contracts.md). Classic: EVM `0xBBbD1BbB4f9b936C3604906D7592A644071dE884`, Solana `BBbD1WSjbHKfyE3TSFWF6vx1JV51c8msKSQy4ess6pXp` (https://docs.allbridge.io/allbridge-overview/bridge-contracts.md). Per [allbridge], Core pools closed in July 2026 and Classic in November 2026: for historical tracing. |
|---|---|
| Deposit | Core `TokensSent` t0 `0x9cd6008e8d4ebd34fd9d022278fec7f95d133780ecc1a0dea459fae3e9675390` -> `TokensReceived`, joined by the messenger's message digest; its OFT lane links by LayerZero GUID (2.8), its CCTP lane by Circle nonce (2.7). Classic `Sent` t0 `0x884a8def17f0d5bbb3fef53f3136b5320c9b39f75afb8985eeab9ea1153ee56d` -> `Received`, by lock id. |
| Lookup | GET `https://api.core.allbridge.io/chain/{SYMBOL}/{txId}` -> `receive.txId` (W: 200 for both Core examples); OFT lane also on LayerZero Scan (W: 200). Classic: lock id -> Solana unlock account (C, no service). |
| Release | Core: anyone may submit the receive (replay-protected); the pool swap changes the amount and can change the asset. Classic: validator-signed unlock to a fixed recipient. |
| Examples (C) | OFT lane 1:`0xa76dee2a6c5c6f06547e4f74cf271d7a8cf7cce05cfbeff2a32ade107190924a` (2026-12-04 14:19:59) -> TRON:`1411fd05fe3a7403552ccae4fe5ffad998ec98253f4d02442e0e56ebf1c75c59` (80.179069 USDT), GUID `0x7c021b74f588df88f256bed57cf42e2265038e2f3afa87ac88716b738b9a71ef`. Classic 137:`0xe856f64ad9bafde760e588f7efd0c83fd6875ec942867831d79fb281d792aacf` (2025-09-21) -> SOL:`27RCbzqBFCqsXU4AFu9Re7NqCM5JWy5v8aKwGD2eWcBKf9ZxrYP4j2KJwTQASywKwVJb4QLrZeVZSMjtH3qhbJwH`, lock id `0x01327a0a53928dfd5af9be5327dc6a61`. Checked 2026-12-05. |

### 2.29 Symbiosis - [symbiosis], [multi-leg]

| Where | Tron Portal `TD4tamFrCq7KvQEB1LArNXr9sKFC6GaAmt`; host chain 13863860: Synthesis `0x45CFd6FB7999328F189aaD2739Fba4Be6C45E5bf`; Arbitrum Portal `0x01A3c8E513B758EBB011F7AFaf6C37616c9C24d9`; BTC forwarder `bc1qa5at4uvku0xeh7zr5xml8gw6xzqg0sluuvuczg75ec42ze5fkzwszcvzeu` (not exercised). Source: symbiosis-finance/sdk-types @dac1d61b `src/crosschain/config/mainnet.ts`. |
|---|---|
| Deposit | `metaRoute` sel `0xa11b1198`; Portal `SynthesizeRequest` t0 `0x31325fe0a1a2e6a5b1e41572156ba5b4e94f0fae7e7f63ec21e9b5ce1e4b3eab` -> host chain (mint, pool swap, `BurnRequest`) -> destination Portal `BurnCompleted` t0 `0xaeef64b7687b985665b6620c7fa271b6f051a3fbe2bfc366fb9c964602eb6d26`. Each leg has its own id; `crossChainID` ties them. |
| Lookup | GET `https://api.symbiosis.finance/crosschain/v1/tx/{chainId}/{hash}` (Tron hash without `0x`; W: 200 with source and destination). It does not name the host-chain tx. |
| Release | A relayer submits the host and destination legs; the output can be swapped on arrival; failures revert through the host; a stuck swap delivers the transit token instead. |
| Example (C) | TRON:`cde5e7737b1e2b07d242113f7116b73e42d502f583fab859d84565e1ba61d9d4` (2026-12-04 23:18:15, 202.741899 USDT) -> host `0x5d7ccdd86943670e05fb304742bae005a941e28daf4e2d4062dd5ebac58ca6f5` (23:19:12) -> 42161:`0x0a4d6cd630d6a4b4713b5dd886601fe2d3f26bf0cc7ac264580b192ea128c8b7` (23:19:20, 200.283018 USDC to `0x1ad5ef5f15e23c297e9eb454de3d6f21c28083e1`), crossChainID `0x15ad0d13428fcd2b70d23a5a8b77716d0f1c6378c5a0b251e9a390cebc4f73ef`. Checked 2026-12-05. |

### 2.30 LI.FI / Jumper - [lifi]

| Where | Diamond `0x1231DEB6f5749EF6cE6943a275A1D3E7486F4EaE` on most EVM chains (others differ, e.g. HyperEVM `0x0a0758d937d1059c356D4714e57F5df0239bce1A`); Tron `TU3ymitEKCWQFtASkEeHaPb8NfZcJtCHLt`; none on Solana or Bitcoin. Source: lifinance/contracts @313eecff `deployments/`. |
|---|---|
| Deposit | `LiFiTransferStarted` t0 `0xcba69f43792f9f399347222505213b55af8e0b0b54b893085c2e27ecbe1644f1` (transactionId, bridge name, receiver, destination chain). The transactionId is a caller-supplied tag: unwrap to the named bridge and link on that bridge's field. |
| Lookup | GET `https://li.quest/v1/status?txHash={hash}&fromChain={id}` -> `receiving.txHash`, `tool` (W: 200 for an EVM and a Solana source). |
| Release | As the underlying bridge. `fromAddress` can be a bundler; swaps before the bridge sit in the source tx. |
| Example | 100:`0x7b45ebd194f9ec146ed711548f9acbd8e59d486e1ca5ab517362416c119d6db7` (2026-12-05 00:46:50; EURe swapped to USDC.e, then Relay) -> 56:`0x3cb58c0d3709dee0aae8b2ef19d860b59b4fb67ffc3646fc50757b27fb47ec3a` (0.162205 BNB from a solver EOA to `0x55c33e0efd8b99ff5f16675e1119b5bc1b2551d2`, not the depositor). Join S with a C tag match (2.17). Checked 2026-12-05. |

### 2.31 Socket / Bungee - [socket]

| Where | Socket Gateway `0x3a23f943181408eac424116af7b7790c94cb97a5`; Swap V3 OpenRouter `0x50cFe7c1938dB66A1a6D2e86D36F39FBef3d5c4a`; Bungee Auto on Base: Inbox `0x3c54883ce0d86b3abb26a63744beb853ea99a403`, Gateway `0x84f06fbacc4b64ca2f72a4b26191dad97f2b52ba` (explorer-verified). Docs: https://docs.socket.tech/about/chain-support.md |
|---|---|
| Deposit | Gateway: the first four calldata bytes are a routeId (a route, not a transfer); link on the underlying bridge. Auto: `SingleOutputRequestCreated` t0 `0xaafaed86f175a2b5a9812043ba82df1a5d0ab905b78d0f4bea5ca66a05b12183`, t1 = requestHash -> `RequestExtracted` (the tx that makes the real bridge deposit) -> destination `RequestFulfilled` t0 `0xd83e4fbd120e768f3bb813ecfa1a2b16c323fa7dfa07db1cd6434b3cbc97bc75`. V3 RFQ: `Fulfilled`, quoteId in data. |
| Lookup | GET `https://public-backend.socket.tech/v3/swap/status?srcTxHash={hash}` (W: 200 for V3; 404 for Gateway/Auto in D). Gateway or Auto over Across: `https://app.across.to/api/deposit/status?depositTxHash={hash}` (W: 200, fill hash); for Auto pass the extraction tx. |
| Release | Auto: the bridge fill credits a solver's receiver contract and a separate tx pays the user - never draw creation -> bridge fill as the user's credit. |
| Examples | A Gateway-over-Across pair (depositId 5953111, C) is in [socket]. Auto 8453:`0xc92aae9396447a777bbf3176b48c4aaa91c69bac76b090b36842d3680a396186` (2025-11-21 17:05:33) -> Soneium 1868:`0x6a7f3fe0b35a40ad74c1d5167e650bab49ec40cd8ce72577f2098e13f3b2a858` (17:05:55), requestHash `0x62113f5511379c668675f1c6c023664da24dfe116d42ce1f8e9687a9c4c2c9e0` (C). A V3 RFQ pair (join S) is in [socket]. Checked 2026-12-05. |

### 2.32 Rango - [rango]

| Where | Diamond `0x69460570c93f9DE5E2edbC3052bf10125f0Ca22d` (about 37 EVM chains); Across middleware on Base `0xB852e653f8FBC099F06DC9D61E269517a4990B73`; Tron `TYWc7X6YHpp2YrFXwLRsofdiL78JRvDd6u` (untested). Source: https://docs.rango.exchange/smart-contracts/deployment-addresses |
|---|---|
| Deposit | `RangoBridgeInitiated` t0 `0x012c155f3836c4edb9222305b909a109f9efa46288efffe40a0e66da3a9a9800`, t1 = requestId, t2 = bridgeId (0 = Across ... 23 = Chainflip): unwrap to that bridge. Via a Rango middleware the destination emits `RangoBridgeCompleted` t0 `0x71e2229d8c5917bef9d5c3b4b1df412ba65253373b25d1c117223dbaaaa7c8d8`, same t1, with a status (0 ok, 1 refund on source, 2 refund on destination, 3 arrival swap failed: the user gets the bridged asset). |
| Lookup | `https://api.rango.exchange/basic/status` needs requestId and apiKey (W: 401). Use the underlying bridge's lookup (here Across, W: 200). |
| Release | As the underlying bridge; the middleware swaps on arrival, then pays `receiver`. |
| Example (C) | 42161:`0x7248e719acba1d608830ca167ea95bae11b738baa39a354b25dbb3f24e5ccf95` (2026-12-04 20:07:19; USDC swapped to ETH, Across depositId 4865662) -> 8453:`0x2beee490d25cdfe47ce25b3179c8afa9e3e9c022c8e7bbb1bea34265b79842cc` (20:07:20; WETH swapped to 0.00225511 cbBTC for the owner), requestId `0x00000000b424286fa702444c8e4f4754910d9abd`. Checked 2026-12-05. |

## 3. When no API links the legs

Try an exact chain join first, even with the service down: derived L2 hash, message hash, indexed id, memo. Only when the destination carries no reference (direct maker transfers, Rhino, Owlto without its API, a deposit channel whose indexer is gone) match by amount and time. **Every such match is H, including a unique one.**

Method: (1) fix asset, decimals, the payer's address and any beneficiary the deposit names; (2) compute the admissible payout from **this route's** fee rule at that block (an encoded quote or code rule is C, a published schedule S, a rule borrowed from another maker H); (3) bound time from source inclusion to the route's deadline; (4) fetch every outflow of the payer in the window - a capped or failed page is "unknown", not "no match"; (5) keep and count every surviving candidate.

| Study (pairings H) | Sample | Tolerances | Result |
|---|---|---|---|
| Meson USDC Ethereum -> Base; fee decoded from each order: net = A - F - max(0.5 USDC, 5 bps) [fee-sample] | 13 consecutive deposits, 2026-10-31 to 11-30, against all 93 pool outflows | +/-1,200 s exact; +/-3,600 s exact; +/-7,200 s and +/-0.01 USDC | 10 unique, 3 unmatched, **0 ambiguous** in each setting. The 10 agree with the order service (S) and release logs (C); the 3 had no release. Three equal nets lay days apart. |
| Orbiter direct maker `0x3bdb03ad7363152dfbc185ee23ebc93f0cf93fd1`, Ethereum -> OP [maker-ambiguity] | first 20 of 31 deposits ending 9007, 2025-01-01/02, against 567 outflows | route code stripped; exact or +/-10^13 wei; 0-20 s or 0-3,600 s | With a 0.00047 ETH fee: 20/20 unique at exact amount; at +/-10^13 wei over 3,600 s, 19 unique and **1 ambiguous**; in 0-8 s, 13 unmatched; with zero fee, 0 matches. The fee is another maker's archived config and no service labels exist: a sensitivity test, not a rate. |
| Rhino OP -> Base (2.27) [native-maker-audit] | 1 deposit | 0-180 s, 11 networks | 9 competing payouts; only recipient equality, an assumption, singles one out. |

What held: an exact route fee and exact integer amounts stayed unambiguous for hours on quiet lanes; a looser amount tolerance created the ambiguity; too tight a window lost true matches. No rate transfers to another maker, lane, period or busier pool. Swaps around the bridge, round amounts and batched Bitcoin payouts defeat amount matching.

## 4. Splits, hops, round trips, swaps, aggregators

| Case | Rule and grade |
|---|---|
| Split across bridges | Prove the gross debit and each child deposit (C); join each child on its own bridge's field. A provider's route plan is S; assigning one pooled balance to several debits is H. |
| Serial hops | Prove both joins and the receipt, swaps and spend in between. Continuity is C only when the protocol hands over itself (Symbiosis host, CCIP forward); else "these funds fed the next hop" is H, bounded for a balance B with traced part T and debit D by `[max(0, D-(B-T)), min(D, T)]`. |
| Round trip | Two independent proofs. The same address or relayer on both legs is H for common control. |
| Swap before or after | Each swap leg in its own units (C); match the bridge on the transit asset; a quote is S. |
| Through an aggregator | Aggregator id and bridge id are separate zero-value tags; aggregator status is S; the bridge join keeps its own grade (2.30-2.32). |
| Partial fills, refunds | Key every payout by destination tx and locator; a refund is a branch to the refund address. |

Worked composite [multi-leg]: Symbiosis TRON:`953fced74b17b7d86e0c7f388cc3ad0a905f374a79228ce4a6b81332a8f43904` (200 USDT) -> host `0xc9a3d89c8342d213716275a1c059929374e8bb2513eb9e7d80bd77b58f0e5ae5` -> 1:`0x48d98db391df9c32e17d85f39256aa6720f7f47839f79c2712c919e9c2f845ce`: two C joins, then USDC -> WETH -> 0.127466173052352988 ETH to `0x525089bf20617ee869b7ac67901c3f9f5fdc4c7c`; one raw USDC unit came from the router's own balance (C fact, H provenance). No user-funded split across independent bridges and no true round trip was found: those rows are method only.

## 5. Charting across a bridge

**Free tools** [free-tools], [evm-import], tested 2026-12-05: no free tool drew a destination edge from a source hash in any test. Automatic following is **unobserved, not disproven**.

| Tool | Observed | Documented coverage (S, vendor pages; seven such citations failed the plane's re-read) |
|---|---|---|
| MetaSleuth | Signed out, search accepted four source hashes (Wormhole, THORChain, CCTP, Hop), then required login; no canvas or Track click reached. | Across, Stargate, cBridge, Hop, Synapse, Wormhole, Optimism Gateway, Polygon PoS, Multichain, PolyNetwork, by clicking **Track** on a bridge node (on click, not on import), with a free-plan quota. |
| Arkham | 403 before any input. | Bridge pairing documented for its API and paid tiers. |
| MistTrack | 403. | Bridge parsing listed under a paid plan. |

Nothing is known for the other bridges in section 2: plan to draw the edge by hand.

**By hand** (prior guide conventions plus one extension, the join edge):
1. One lane per chain; chain-qualify every node.
2. Source movement (solid): sender -> bridge contract or vault, with asset, raw and display amount, time, tx hash, log locator.
3. **Join edge**, zero principal, heavy or dashed, deposit event -> release event: `[grade] protocol/version - link field = value - src chain:tx:log -> dst chain:tx:log - lookup used - date checked`. Dotted, with every surviving candidate, when H.
4. Destination movement (solid): paying pool, vault or solver -> credited holder, then arrival swaps. Relayers, executors and bonders are annotations, not nodes on the money path.
5. Fees, gas refunds and solver reimbursement on side branches; a memo annotates the vault deposit.
6. Full hashes in labels or a keyed ledger; end at a credited holder or a stated cutoff.

Mermaid and diagrams.net (free) both draw solid, dotted and heavy labelled edges.

## 6. Limits and open items

- **No worked pair:** Base -> Ethereum; Polygon Plasma; other ZK-stack chains; Synapse V2, legacy and CCTP; Stargate, Chainflip and Relay lanes with Solana, Tron or inbound BTC; a Celer refund; an Orbiter direct-maker pair with any link; a Rhino pair better than H; a Bitcoin leg for Meson, Symbiosis or Relay.
- **Lookups not answering:** Orbiter (untested), Hop (530), Rhino, Squid, Rango and Relay-by-hash (key).
- **W** ran 55 lookups and re-read over 90 receipts or outputs. Public RPCs did not serve six printed non-EVM hashes at W (Solana: 2.10 source, 2.8 Legacy Mesh destination, 2.28 Classic destination; Tron: 2.26 first source, 2.29 source, 2.28 OFT destination): those receipts rest on D.
- **Flagged sources** (plane re-read, unnamed): [stargate] 3, [maker-ambiguity] 2, [free-tools] 7, [owlto] 2: their vendor and docs statements are S of reduced weight; chain reads stand.
- Registries change: re-read an address before relying on it. Examples are single observations, not fee or timing guarantees.

## 7. Results this report rests on

Goal results (batch/item; every batch name starts `dsi-`), dated 2026-12-05: e1-pilots/{arbitrum, cctp, portal, thorchain}; e3-audit-native/native; e2-stargate-repair/stargate; e2-messages/{oft-usdt0, mayan, axelar-squid, ccip, hyperlane}; e2-liquidity/{dln, relay, hop, cbridge}; e4-synapse-credit/synapse; e3-maker-pairs/orbiter; e4-owlto-completion/owlto; e2-native-maker/{maya, chainflip, meson, rhino}; e2-routes/{allbridge, symbiosis, lifi, socket, rango}; e3-fee-cohort/fee-matched-sample. Via the goal's two root merges: e3-audit-{pilots, messages, liquidity, native-maker, routes}, e2-matching-check/maker-ambiguity, e2-composition/multi-leg, e2-tools-retest/free-tools, e3-chart-import/evm-import, e2-conventions-check/prior-guide.
