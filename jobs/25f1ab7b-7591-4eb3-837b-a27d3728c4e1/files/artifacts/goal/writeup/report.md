# D.S.I. — A field guide to tracing crypto assets

“The deposit address received 12.5 USDT and forwarded 12.5 USDT to a wallet published by Bitfinex.” A second investigator can check both transfers and the wallet disclosure. Identifying the credited customer takes another record. This guide shows how to make that distinction at each hop.

## Quick start

1. **Pin the seed.** From a hash, select the particular asset movement and beneficiary. From an address, find the relevant credit and opening balance. Record the network, full address, UTC window and closing block or slot. Identify tokens by chain and contract or mint.
2. **Check settlement.** Verify block hash and receipt success, including the relevant inner call. Use confirmed Bitcoin outpoints, solidified Tron receipts and finalized Solana transactions with `meta.err=null`. Note confirmation depth and revisit provisional observations. [EVM RPC][rpc] · [Bitcoin API][esplora] · [Tron receipt](https://api.trongrid.io/walletsolidity/gettransactioninfobyid?value=418d54d7396993370968457aeef74ba65fd57dde01d8b5a91f298276e645fe62) · [Solana RPC][solRpc]
3. **Write one edge.** Preserve debited and credited accounts, exact raw units, decimals, transaction ID and locator. Separate signers, operators and fee payers. Reconcile fees, refunds, change and rent. For conversions, find the delivered asset and its recipient.
4. **Follow branches.** Queue the largest supported case amount first. Keep siblings, small receipts and mixtures in the ledger. State the allocation or stop where no defensible link remains.
5. **Hand off.** Name the endpoint, amount, cutoff, reason and evidence needed to resume. Give the reviewer a signed-out chart link and the records needed to reproduce it.

|Evidence key|What the edge or label can establish|
|---|---|
|**C · proven by the chain**|An executed value transfer, outpoint spend, emitted event, state or matching protocol identifier. Verify the emitter and effect.|
|**S · service’s own data**|A dated deployment, disclosed wallet, order or customer record. Limit the claim to the address, network and period it covers.|
|**H · inference (heuristic)**|A pattern, third-party attribution or allocation model. Give an alternative and the evidence that would distinguish it.|

## 1. Reading a transfer

Transaction links contain the full ID. Tables give the **lookup date**. Case times are **UTC block times**. For Ethereum Blockscout JSON, append `/logs` or `/raw-trace` to the transaction URL. On Base use the hash with `eth_getTransactionReceipt`. [Base RPC][baseRPC]

On EVM chains match the four-byte selector to the historical contract ABI. For ERC-20, `Transfer(address,address,uint256)` has topic 0 `0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef`, indexed from/to and an amount in data. ERC-721 uses that signature with an indexed token ID. ERC-1155 single/batch logs distinguish operator, sender, recipient, IDs and quantities. Identify the emitter before interpreting the amount. [ERC-20][erc20] · [ERC-721][erc721] · [ERC-1155][erc1155]

### Native coins on an EVM rollup

|Chain|Address / source|Signal|Transaction|Checked UTC|
|---|---|---|---|---|
|OP Mainnet (10)|Transaction recipient `0x8ba40548fe9e7a1396d333f09c88f558e6b71028`|Successful positive `value`, empty input and no logs|<https://optimism.blockscout.com/api/v2/transactions/0x8360b8446a69ace2e1e744df2ecfc64067489ab3c00518fd6c39f14c812dda2e>|2026-12-04|

On 2025-04-24 at 04:47:35, block 134935639 paid **299,978,549,109,000 wei** directly to the listed recipient. Follow its ETH value. The sender also paid 21,450,891,000 wei for L2 execution and 238,120,232,010 wei in L1 data fees. Keep fee vaults off the principal path. Apply the rollup fee rules in effect at the block. [OP fees][opF]

### Direct token transfers

|Chain|Address / source|Signal|Transaction|Checked UTC|
|---|---|---|---|---|
|Ethereum|USDT `0xdAC17F958D2ee523a2206206994597C13D831ec7`. [Issuer list][tether]|`transfer(address,uint256)` = `0xa9059cbb`, followed by the token’s `Transfer`|<https://eth.blockscout.com/api/v2/transactions/0x7f5d895ce0eca61d4e3230b7d3471c60c7dc507e1e400e1b5c449e54cfca9a98>|2026-12-04|

On 2025-12-19 at 15:06:47, log 347 credited **50 USDT** (50,000,000 raw) to `0xbaf4b1af7e3b560d937da0458514552b6495f8b5`. Filter this emitter’s subsequent logs by that recipient. The outer target is the token contract. A different emitter using the same symbol belongs on a different ledger.

### Internal transactions and wrapping

|Chain|Address / source|Signal|Transaction|Checked UTC|
|---|---|---|---|---|
|Ethereum|Verified WETH9 `0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2`. [ABI][wethABI]|`withdraw(uint256)` = `0x2e1a7d4d`, `Withdrawal(address,uint256)`, value-bearing child call|<https://eth.blockscout.com/api/v2/transactions/0x865b59f21664d2462254b95b1414107c8a571c9738173bd9b4b51f540e8552d1>|2026-12-04|

On 2026-12-04 at 21:58:35, frame `[0]` paid **0.008965535728221361 ETH** from WETH9 to `0x9d6588604d7e6d1d7a8fcf354ddb8ff658a51f24`. Continue there in ETH. The event and value call describe one unwrap. Drawing the outer caller → WETH9 reverses the payment. Check success of the frame and every ancestor. Internal calls share the root hash. [Executed call][wethCalls]

### Approvals, delegated spending and permits

|Chain|Address / source|Signal|Transaction|Checked UTC|
|---|---|---|---|---|
|Ethereum|Circle USDC, Uniswap v3 SwapRouter `0xE592427A0AEce92De3Edee1F18E0157C05861564`. [USDC][circle] · [Router][uniV3]|`approve` = `0x095ea7b3`, `Approval(owner,spender,value)` then `transferFrom` = `0x23b872dd` and token `Transfer`|<https://eth.blockscout.com/api/v2/transactions/0x0f8271a9c85e0eccc977a8a3798c162072b745507e12d28c0999de114a79f6ae> · <https://eth.blockscout.com/api/v2/transactions/0x9516d25b8ff060e396644fd68a39e675091f08912c0fec62e909450fd36d5716>|2026-12-04|
|Ethereum|Permit2 `0x000000000022D473030F116dDEE9F6B43aC78BA3`. [SignatureTransfer][permit]|Token `Approval`, then `permitTransferFrom` = `0x30f28b7a`. Read permitted amount, requested amount and recipient|<https://eth.blockscout.com/api/v2/transactions/0x87bd1653dc28a0bc5efb40ea20dfda4926afe1fb7bde59ec5930bde7d71559e3> · <https://eth.blockscout.com/api/v2/transactions/0x18bbe501fe57b3d8efbf98eb1ccacafd0b814c3e96996a9d280b6e0f4f7f423c>|2026-12-04|
|Base (8453)|USDC `0x833589fcd6edb6e08f4c7c32d4f71b54bda02913`. [Issuer][circle]|Direct `transferFrom`, log 148, historical `allowance(owner,spender)`|<https://blockscan.com/tx/0xdd06eafb1aaeef0f7f4e6dff83ab67103cdd22b6d929707d32cbbffffc888eec>|2026-12-04|

**Allowance.** At 2026-12-04 14:23:47 the owner authorized 140 USDC. Twelve seconds later trace `[0,2,0]` pulled **140 USDC** into the pool (log 383). Log 382 delivered **140.183719 USDT** back. Allowance was 0 → 140 → 0 over blocks 26557363–26557365. Follow the USDT proceeds. Permission gets an annotation and no value edge.

**Permit2.** At 2025-09-27 22:29:47 log 77 approved Permit2 up to uint256 maximum. At 22:30:47 a signature allowed **5 USDC**, but calldata requested **1 USDC**. Log 70 moved **1,000,000 raw units** from `0x9EC62617FC14696d3ADC671e7CcE43ac8FC307F7` to `0x0294C89493E28c91A0E87CfB04fc241AC4D8B1e0`. Continue at that recipient. A search for Permit events alone misses this signed authorization. [Token log][spendLogs]

**Base.** At 2026-12-04 21:39:51 a third-party spender paid gas to move **1,025.39 USDC**. The token log identifies owner and recipient. The allowance reduction was observable, its original grant hash unknown.

### Contract wallets and multisigs

|Chain|Address / source|Signal|Transaction|Checked UTC|
|---|---|---|---|---|
|Ethereum|Safe proxy `0x48760d0e25ddb719e367203e0a899651909f5db5`. [Safe implementation][safe]|`execTransaction` = `0x6a761202`, `ExecutionSuccess`, inner call and token log|<https://eth.blockscout.com/api/v2/transactions/0xfc6323368a1d2b5e36eda852ecd420736bcc0711bfe5d920aa5e3635118a0c85>|2026-12-04|
|Base|EntryPoint v0.6 `0x5ff137d4b0fdcd49dca30c7cf57e578a026d2789`. [Release][ep]|`handleOps` = `0x1fad948c`, `UserOperationEvent`, operation sender, success and paid gas|<https://blockscan.com/tx/0x20de15e0d95b2b215feadc05cb251851d52ba797ec921339b2248262b89ae970>|2026-12-04|
|Base|Delegating account `0x4862e042ca1edb6e16792f2c77937a56e207cd75`. [EIP-7702][e7702]|Type `0x04`, authorization list, delegated code prefix `0xef0100`|<https://blockscan.com/tx/0x4dcef523e332d8a81342563c06473a3e0553ffa2ad35d9d2b0a398f2481b61dd>|2026-12-04|

**Safe.** On 2025-08-04 at 16:04:59, USDC log 467 paid **500 USDC from the Safe** to `0xf585394405180bdaa6d4e4446a9c4d6f67cfacab`. At block 23068779, `getOwners()` and `getThreshold()` returned four owners and threshold three. Verify inner success and the token log. The submitter paid gas. A Safe transaction hash and its Ethereum transaction hash are different identifiers.

**Smart account.** On Base at 2026-06-09 09:58:51, USDC log `0x13e` sent **5 USDC** from the smart account to a receiving contract. Log `0x140` forwarded **4.98 USDC**. ERC-1155 inventory moved separately. Group calls by operation hash, sender and success. The bundler submitted, the EntryPoint executed and the paymaster sponsored. H · Inference: a shared paymaster can serve independent accounts. In the separate revocation, historical code changed from a delegation designator to empty between blocks `0x2cec37c` and `0x2cec37d`. Record the authorization change without a funds edge. [Account abstraction][erc4337]

### Batch payments

|Chain|Address / source|Signal|Transaction|Checked UTC|
|---|---|---|---|---|
|Ethereum|Disperse `0xD152f549545093347A162Dce210e7293f1452150`. [Verified contract][disperseProto]|`disperseEther(address[],uint256[])` = `0xe63d38ed`, then value calls. Token batches produce per-recipient logs|<https://eth.blockscout.com/api/v2/transactions/0x3c0f47a0dfcd8f9791e06ae983453f2e1d1044c9cf65b0a331428a526ca5d729>|2026-12-04|

At 2026-07-03 18:23:59, **0.209754453507338760 ETH** funded four internal payouts of **0.052438613376834690 ETH** each. Follow frames `[0]` to `[3]` as four recipient branches. The batch contract’s gross receipt reconciles all four. Adding it as a fifth payout doubles principal. [Four child calls][batchCalls]

### Positive dust

|Chain|Address / source|Signal|Transaction|Checked UTC|
|---|---|---|---|---|
|Ethereum|USDT issuer contract. [Tether][tether]|`transfer` = `0xa9059cbb`, positive `Transfer` below the case’s materiality floor|<https://eth.blockscout.com/api/v2/transactions/0x75fdcf124bb26f3993deb228b606ab9b4001debf90f32f08913ab16319bd07f3>|2026-12-04|

On 2025-10-12 at 05:53:23, log 373 credited **0.000988 USDT** (988 units) to `0xcef53453eA62ABEcBE2804891DEd641baFE15C12`. Since June 18 the sender had nine indexed positive token transfers to four recipients. No outgoing USDT from this recipient appeared through block 23559779. H · Inference: repeated dusting or small test payments. Keep the value, apply the case’s expansion floor, and reconsider if the receipts converge. Receipt alone says nothing about consent.

### Address poisoning and lookalikes

|Chain|Address / source|Signal|Transaction|Checked UTC|
|---|---|---|---|---|
|Ethereum|The genuine issuer’s USDT logs carry both full destination addresses. [Explorer’s poisoning guide][poison]|Real `Transfer` of 50 USDT, then a batch containing zero-value `transferFrom` calls|<https://eth.blockscout.com/api/v2/transactions/0x7f5d895ce0eca61d4e3230b7d3471c60c7dc507e1e400e1b5c449e54cfca9a98> · <https://eth.blockscout.com/api/v2/transactions/0xfc1ea6df1228546a9634dd26cf1bf602f1f7fcb0540752c8c95def0743c091be>|2026-12-04|

The genuine 50-USDT destination was `0xbaf4b1af7e3b560d937da0458514552b6495f8b5`. At 15:10:11 on the same day, 17 blocks later, a different signer’s batch recorded **0 USDT** at log 344 to `0xbaff2f13638c04b10f8119760b2d2ae86b08f8b5`. Compare all 20 bytes and the issuer. H · Inference: the similar ends and timing fit history poisoning. Preserve the zero as evidence, add no economic edge, and continue at the genuine address.

### Bitcoin inputs, outputs and change

|Chain|Address / source|Signal|Transaction|Checked UTC|
|---|---|---|---|---|
|Bitcoin|Input script reused at output 1, address `bc1qrgl0yu3zuglvcgrdsglc5a8zdsud6n023naqaz`. [Esplora fields][esplora]|`vin[i].txid:vout`, referenced prevout, `vout[n].scriptpubkey`, outspend. No contract or selector|<https://mempool.space/api/tx/cabfe9bbb7eab3bc961aa95b3fc6ec36ebe6e2e52dcbba3bdbdeb8f1cad05cc2> · <https://mempool.space/api/tx/f5a3c5221f81fbc0f1641a7ce23765d52fb1c673b56dba6426c2887d13ea23af>|2026-12-04|

At height 900000 (2025-06-06 05:41:39), input 0 consumed **526,777 sat** from `9b55b3587e7ac3833a55ca4927a02c3b065a89d1546f97e808a8ce8d29aa25d4:0`. Output 0 paid **105,735 sat**. Output 1 returned **418,777 sat** to the input script. Fee **2,265 sat**. H · Inference: output 1 is change, though a self-payment or shared script also fits. Output 0 remained unspent at lookup. Output 1 became input 0 of the second tx at height 900001, merging with **2,896,689 sat**. Stop unique attribution at the merge. Reused-address history is a poor substitute for the exact txid and output index. [Outspends][bitspend]

### Solana token accounts

|Chain|Address / source|Signal|Transaction|Checked UTC|
|---|---|---|---|---|
|Solana mainnet-beta|USDC mint `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v`. [Circle][circle]|SPL Token `transferChecked`, source/destination token accounts and authority, mint, pre/post balances by `accountIndex`|<https://blockscan.com/tx/2yAMsyM5wsspR3nhkksPqCWK6yhM5ii4TEeCv8RMCqgb8sCQGim7EwQdyeLHbYhfjn7yo1uXFN3oXvH2pfUBENMA>|2026-12-04|

At slot 470976698 (2026-11-18 14:59:08), instruction 2 sent **21.186076 USDC** from `EHvKAjHGTfQqs4cbeXmjQS6XKWLkpEhioxX7dNWGMsyc` to newly created ATA `E2We22X652V3dyEm3ndwxsniispNU1YhX32XLTWFAUGK`, authority `HuNUYZ1MZT6eXWdj64xhCTeWAXjqNdsLkq3GjaTATMvU`. Instruction 3 paid a second token account **0.2 USDC**. Keep the 25,075-lamport fee and 1,488,440-lamport account funding separate. Follow the specific mint/account. The Token Program owns the account at runtime. Its token authority, delegate and fee payer are separate roles. Check inner instructions and resolve versioned account indices. [Account model][solToken] · [RPC fields][sol-fields]

### Tron TRC-20 and native TRX

|Chain|Address / source|Signal|Transaction|Checked UTC|
|---|---|---|---|---|
|Tron mainnet|Tether USDT `TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t` (network hex `41a614f803b6fd780986a42c78ec9c7f77e6ded13c`). [Issuer][tether]|`TriggerSmartContract`, `transfer` = `a9059cbb`, USDT receipt `Transfer`. Native TRX uses `TransferContract`|<https://api.trongrid.io/walletsolidity/gettransactioninfobyid?value=e6393d483d4c161025347c2175896ec9fdadb152ea039e102638fc8d109a79f0> · <https://api.trongrid.io/walletsolidity/gettransactioninfobyid?value=f1544b182f529edd552c0e44bf23da15a9c426472b932740c1505415268876cd>|2026-12-04|

At block 77962991 (2025-12-01 01:00:00), log 0 paid **18 USDT** from `TBEziYMcmuPYoFdRmHNtC82vgaP2ucV7Ua` to `TEvXAxp8MfCeXYvPBQfAAvaPeEKtYHg4BG`. Read recipient topic 2. Take the low 20 bytes, prepend network byte `41`, and Base58Check-encode. The token contract is the outer target. Execution used 64,285 energy with **0 TRX charged**. In the second example, the native transfer delivered 15 TRX, denominated in sun (10⁶ per TRX). Follow token and TRX separately. [Address format][addresses] · [Native record][tronTx]

## 2. Patterns that warrant a closer look

A pattern describes a set of transfers. Each threshold below is a **screening choice (H · inference)**. Report the window, candidate count and a plausible ordinary explanation. A matching shape alone establishes neither common control nor laundering. Label each edge with its own evidence even if an entire sequence fits a pattern.

### Peel chains

|Chain|Address / source|Signal|Transaction|Checked UTC|
|---|---|---|---|---|
|Bitcoin|Repeated input/output script at `bc1qns9f7yfx3ry9lj6yz7c9er0vwa0ye2eklpzqfw` in the linked prevouts|Repeated one-input, two-output spends. Follow the exact larger outpoint into the next input|<https://mempool.space/api/tx/eacf0b72d5fff4cd5827c56eacbd5b3ccc302be68d851b2ae2126b5110d5d580> · <https://mempool.space/api/tx/fe9fcf342a4a3313f8792b78bc509dae35ed78bd72e64c681a07abc8062cf3e4> · <https://mempool.space/api/tx/a016c851b34ee492e5a21d1cfb2a2d7c2bd35e41cc745523b0f8dc7944d0d66b> · <https://mempool.space/api/tx/40c4453a7c0564ca82c84a69bf7f21dfdad123ed39139447586d4fcee875b739> · <https://mempool.space/api/tx/131f88b7efff4b6b7aa812a6abda796aceaab43ae030bbe8be5d853d346ed801>|2026-12-04|

In block 902522 (2025-06-24 13:11:03), five transactions repeatedly spent output 1. Output 0 paid **551,433 / 50,070 / 26,334 / 645,095 / 24,041 sat** in order. Over 90% returned each time to the repeated script, ending at **43,022,700 sat**. Follow that outpoint first and retain the five side branches. H · Inference: repeated change and payments, also typical of an ordinary spending wallet. Size or output order alone cannot assign ownership. End this model at the [next multi-input spend](https://mempool.space/api/tx/99fe2dbfb4e16eb35f7ef0c7ea0931f754e9986aac77edddd1e58a63141621d2).

### Splitting a balance

|Chain|Address / source|Signal|Transaction|Checked UTC|
|---|---|---|---|---|
|Ethereum|Intermediate `0x9d7ee9bcddeba69b4f25d247929783530f59b4fa`. [USDC issuer][circle]|Same token emitter, one credit then two distinct debits to different recipients within five minutes|<https://eth.blockscout.com/api/v2/transactions/0x9db0c20f725ed5571d3b9c334dc7987afcb28d2c291973ea78f03ff3758d0d4d> · <https://eth.blockscout.com/api/v2/transactions/0x9461ae816811bd2fffc074e370058558cf822d88b3daf46059b0b6a3a243f9c9> · <https://eth.blockscout.com/api/v2/transactions/0x3e3a1f3e49df8caf2913172fb4b72eacae7a591ddba38c546f0b678828ad11b7>|2026-12-04|

On 2025-07-28 at **01:40:35**, log 572 credited **16 USDC**. At **01:41:23** and **01:42:47**, logs 1082 and 351 sent **12** and **4 USDC** to different recipients. H · Inference: a split of the credit, also consistent with two bills. Take the 12 first and retain the 4. The recipients already held **38.244236** and **42 USDC** respectively. Later outflows need allocation. Following the outer token contract would lose both branches. [First recipient][ta] · [Second recipient][tb]

### Consolidation

|Chain|Address / source|Signal|Transaction|Checked UTC|
|---|---|---|---|---|
|Bitcoin|The example’s sole output pays `bc1qkf2nsxljerqr54emkcw8kshyy5hv07zjjdw32d`|Multiple referenced inputs, one dominant output, no equal-denomination output set|<https://mempool.space/api/tx/04c82095a0ac23a50e524aecb7ea4728ddbc36180d4864284a009dd7cc06a8ac>|2026-12-04|

At 2025-01-05 22:13:51, five inputs from three addresses totaled **605,867 sat**. Output 0 received **566,417 sat**, leaving **39,450 sat** as fee. It was unspent at lookup. H · Inference: one wallet consolidated inventory. Collaborative spends can combine independent controllers. Follow the outpoint and resist clustering its inputs by default. [Outspend][conSpend] · [PayJoin][bip78]

### Round amounts

|Chain|Address / source|Signal|Transaction|Checked UTC|
|---|---|---|---|---|
|Ethereum|Intermediate `0xd02a5d811ac2fd41f059f3b5c0c289507136486e` in both transactions|Native `value` modulo a predeclared grid. Compare against other movements in the same hour|<https://eth.blockscout.com/api/v2/transactions/0xecd56fc513c5de6ea36106a27df3801b580c5b0ef053c553cb3f5e206b70e9e0> · <https://eth.blockscout.com/api/v2/transactions/0xac81f654fea016db0a1c33360829a65dbe989352cc8a5b8eb42ab0f462e64798>|2026-12-04|

At 2025-12-13 00:20:23 and 00:29:59 the intermediary received then paid **1 ETH**, 576 seconds apart. Its prior balance was about 0.055987 ETH. The same UTC hour contained **30 other** top-level 1-ETH transactions. H · Inference: forwarding or unrelated round payments. Continue along the verified debit and disclose the prior balance. Amount matching across unrelated addresses cannot identify the next holder.

### Short intervals and repeated timing

|Chain|Address / source|Signal|Transaction|Checked UTC|
|---|---|---|---|---|
|Ethereum|Intermediate `0xf9486bc6cbf3ad5d845011230983509daffb3353`|Successful positive native value, 0–120 s after receipt, at least 99% of credit. Count competitors|<https://eth.blockscout.com/api/v2/transactions/0xed9192465eabdabc47277fd99bbe80a20fa02e022b15f9ac1dbbffbdb35414ea> · <https://eth.blockscout.com/api/v2/transactions/0xda45a5e7ae6f7eb1f6a98b29e2e3828f619fd8ee51a178bf5676940abd3d166c>|2026-12-04|

On 2025-03-08 at 05:14:59, **0.03416148 ETH** arrived. At 05:16:11 the address sent **0.034145446557246 ETH**. Fees were **0.00001215619965 ETH** and residue **0.000003877243104 ETH**. Only one eligible outflow appeared in the two-minute address window. H · Inference: rapid forwarding, also consistent with a routine sweep. Follow the actual recipient. Block time measures inclusion. Recurring-hour claims require multiple dates and comparison windows.

### Fresh wallets

|Chain|Address / source|Signal|Transaction|Checked UTC|
|---|---|---|---|---|
|Ethereum|Intermediate `0xe9c86c0c42eb75e653f63732897b6e0bf6764bf2`|First observed credit, outgoing nonce 0, short first-spend interval, subsequent activity to a stated height|<https://eth.blockscout.com/api/v2/transactions/0x14e0225e62f25ca377af192eb50b3151d6909fa8403af82b2a36a96e86f17375> · <https://eth.blockscout.com/api/v2/transactions/0x7e048905d93a0e0200913d98d1fc95dab29094d642f98ce392b3029288804375>|2026-12-04|

On 2025-11-28 at 22:00:59 the address received **0.00823615 ETH**. At 22:01:23 it sent **0.0082349227130482 ETH** with nonce 0. Its nonce was still one at block 26559555. Follow that debit. H · Inference: a one-use forwarder or ordinary new wallet. Check bounded token and inner-call histories. First observed use cannot date key creation.

### Shared gas funders

|Chain|Address / source|Signal|Transaction|Checked UTC|
|---|---|---|---|---|
|Ethereum|Common source `0x956c1feb74d5a8604602b2856615662770ef4f3f`|Distinct first observed credits from same sender followed by fee-paying activity|<https://eth.blockscout.com/api/v2/transactions/0x61352181dccb16ea8931db471ed8e696dc90dcb34a35ddd6219c0870ea9689d2> · <https://eth.blockscout.com/api/v2/transactions/0x7fb8a1c2bcd53094c84482e962a83c90f65100d33e109c041ee33358162d48eb> · <https://eth.blockscout.com/api/v2/transactions/0x197110987f726edeab858486e0b297e9601770eef6a00396155aa9f0110661dd>|2026-12-04|

On 2025-07-26 at 01:28:59–01:29:47, three addresses received **417,788,811,799,668 / 417,788,811,799,666 / 417,788,811,799,666 wei** from one sender. They first spent 648–684 seconds later. H · Inference: coordinated setup, a faucet or a common sponsor. Keep three addresses and follow each asset separately. [First spend](https://eth.blockscout.com/api/v2/transactions/0xf8537caa7babba9bd7e32d7eb05e306951b1c88b29940dbe12c0689cc7065a94) · [Second](https://eth.blockscout.com/api/v2/transactions/0x58ffa87a4aeb1d6ef43e2432da0fe066fc7e97aaefabd69a5627bf50f548af6d) · [Third](https://eth.blockscout.com/api/v2/transactions/0x2e4eb88f8a56bdbe85daa2c70ab1b6e6f5b2e5dcb3ef913a921612a7a4793a61)

On Tron, ENERGY in `DelegateResourceContract` grants use of resources backed by staked TRX. The receiver gets neither liquid TRX nor USDT spending authority. Shared resource suppliers can serve independent users. The exchange example uses a liquid TRX top-up. [Protocol schema][schema]

## 3. Following funds through services

Identify what the service does in this transaction. At a transparent swap or payment, execution may expose the recipient. At a pooled custodian or a privacy boundary, the defensible customer trace may end with the incoming payment.

### DEX swaps

|Chain|Address / source|Signal|Transaction|Checked UTC|
|---|---|---|---|---|
|Ethereum|Uniswap SwapRouter02 `0x68b3465833fb72a70ecdf485e0e4c7bd8665fc45`. [Deployments][uniV3]|`multicall` (`0xac9650d8`), pool `Swap`, token transfers and native refund|<https://eth.blockscout.com/api/v2/transactions/0x61501f0da0052d7990339bdb44c22870ec2129585b1890feb4e2586e62eb58b0>|2026-12-04|

At 2025-10-10 07:08:47 the payer supplied **0.022178663630904000 ETH**. The router refunded **0.000105018071235405 ETH**, wrapped **0.022073645559668595 ETH** and paid that WETH into the pool. Log 284 delivered **95.319290 USDC to the original payer**. Follow that address in USDC. Match signed pool deltas to token transfers and record one conversion. Counting the router’s receipt or the `Swap` event again inflates volume. [Call trace][dexCalls] · [Pool ABI][uniEvent]

### Aggregators, fillers and routed swaps

|Chain|Address / source|Signal|Transaction|Checked UTC|
|---|---|---|---|---|
|Ethereum|UniswapX V2 Dutch Order Reactor `0x00000011F84B9aa48e5f8aA8B9897600006289Be`. [Deployments][unix]|`executeWithCallback` = `0x0d335884`, `Fill(bytes32,address,address,uint256)`, order hash, filler, swapper|<https://eth.blockscout.com/api/v2/transactions/0x094e0e3fbaaaea3ff8fdd43ac3446ca2d320981bedbd00c42020697e7b4c55d4>|2026-12-04|
|Solana|Jupiter `JUP6LkbZbjS1jKKwapdHNy74zcZ3tLUZoi5QNyVTaV4`. [Program][jup] · [Venue map][jupmap]|`route` discriminator `e517cb977ae3ad2a`, inner token instructions, `SwapEvent`, unwrap|<https://blockscan.com/tx/5WsvWrFYQrigvJkrvtdkpno6kYqepSPziprZJzh6oFuTq6B5UrKGJ9juYVekT5EbtehAXm9xbp4ZNG26hqrBmtbG>|2026-12-04|

**UniswapX.** At 2025-10-11 07:19:35, log 478 debited **20 USDT** from swapper to filler. The filler unwrapped **0.005090781011836833 WETH**. The reactor paid **0.005078141800394071 ETH** to the swapper and **0.000012639211442762 ETH** to a second address. H · Inference: the second leg is a fee. Log 480 binds the order. Follow the swapper’s ETH. A filler can settle from inventory, with no pool swap. [Service order][unixorder]

**Jupiter.** At slot 409025548 (2026-03-26 16:48:38), instruction 3 exchanged **87.882465 USDC for 1.007661309 WSOL** through inner token calls. Instruction 4 closed the temporary account and paid **1.007661309 SOL** to `FxCKFWE7FZJY2GC4tdwcSTfXr67tu27N8ohmiMQ6LAdR`. Separate **0.002039280 SOL** of storage reserve from the close. Trace the final SOL recipient. Counting WSOL and unwrapped SOL as two receipts doubles proceeds. [IDL][sol-idl] · [WSOL][sol-sync]

### Centralized exchange deposits and hot wallets

|Chain|Address / source|Signal|Transaction|Checked UTC|
|---|---|---|---|---|
|Tron|Candidate deposit `TJmV955HUWVUgjbzWBiPxNwHh7dnyZAiHJ`. Collector `TXFBqBbqJommqZf7BV8NNYzePh97UmJodJ` appears on [Bitfinex’s wallet list][sweepTag]|Two USDT `Transfer` logs, index 0 in each receipt, separated by native `TransferContract`|<https://api.trongrid.io/walletsolidity/gettransactioninfobyid?value=418d54d7396993370968457aeef74ba65fd57dde01d8b5a91f298276e645fe62> · <https://api.trongrid.io/walletsolidity/gettransactioninfobyid?value=f1544b182f529edd552c0e44bf23da15a9c426472b932740c1505415268876cd> · <https://api.trongrid.io/walletsolidity/gettransactioninfobyid?value=2747dff557095a11fc68433921dbb5d6a32788ac038505563720177a9e71bb1f>|2026-12-04|
|Ethereum|Candidate deposit `0x7d5a88665b214203fA81AC8afa6B337279d230DD`. Collector `0x28C6c06298d514Db089934071355E5743bf21d60`. [Explorer tags][bma]|Native ETH receipt, token sweep, native sweep to a common collector|<https://eth.blockscout.com/api/v2/transactions/0x6068a09a673ffc86dc4f231d6240d1a9e61ea40134a3cb3f8fe4e0d76a4ad3fa> · <https://eth.blockscout.com/api/v2/transactions/0xf31d7fe1554192c38a747b64a7f1263ee3193902906587f8a9ca079422c7ccdc> · <https://eth.blockscout.com/api/v2/transactions/0xdce83ebb6b33abc13ee8b2cba74ff21ae2f2e19c67e3d95cb968822d41ba0792>|2026-12-04|

**Tron, 2025-12-31.** At **23:23:30** the deposit received **12.5 USDT**. At **23:25:09** a third address sent the deposit **15 TRX**, paying **1.1 TRX**. At **23:26:57** the deposit sent the collector **12.5 USDT**, paying **6.4285 TRX**. These are three C edges. Bitfinex confirms the collector role (S). H · Inference: the intermediary was exchange-assigned and the TRX funded execution. An independently controlled forwarder also fits. Keep the TRX sender off the USDT path. [Top-up record][tronTx] · [Bitfinex disclosure][sweepTag]

**Ethereum, 2026-11-08.** The address received **0.00365433 ETH** at 07:22:23, sent **10.47 ZRO** to the collector at 07:23:11, then sent **0.0036509457 ETH** there at 07:23:47. Both fees, **0.0000023343 + 0.00000105 ETH**, explain the ETH difference. H · Inference: collection at a Binance-tagged wallet. The initial ETH could itself be operational funding. [Tag provenance][bma]

**Custody endpoint.** “The public customer trace ends at the deposit address. Its sweep to the hot wallet supports the custody interpretation. Account credit and later withdrawals are unverified.” Resume only with deposit assignment, account credit and a withdrawal record linked to a chain transaction. [Exchange record fields][binsdk]

### Instant exchanges and swap services

|Chain|Address / source|Signal|Transaction|Checked UTC|
|---|---|---|---|---|
|Ethereum|Candidate deposit `0x45F35647FB1446Ae97b9DcF61fd093b57FCf1b7d`, collector `0x4E5B2e1dc63F6b91cb6Cd759936495434C7e972F`. [Explorer attribution][bmb]|Native receipts with empty input. The service order carries the payout association|<https://eth.blockscout.com/api/v2/transactions/0x58b728e1d8f0e4b8cdd85755892695dc743b7af909d313172c9c5b956b0ce148> · <https://eth.blockscout.com/api/v2/transactions/0xede18e96e6d04c0b5a2285753aa280448683f7fa1e63f0417b7bb667569a69b8>|2026-12-04|

On 2026-12-04 at 21:21:35 the first address received **0.01244598 ETH**. At 21:26:59 it forwarded **0.01240692 ETH** and paid **0.00003906 ETH** in gas. H · Inference: a sweep to the address tagged “FixedFloat: Hot Wallet 2,” also consistent with an independent payment. Stop there. An authenticated order can bind incoming, payout and refund IDs (`from.tx.id`, `to.tx.id`, `back.tx.id`). Verify each on its own chain. No order linked this deposit to a payout. [Order API][ffapi]

### OTC desks

|Chain|Address / source|Signal|Transaction|Checked UTC|
|---|---|---|---|---|
|Ethereum|`0x0548F59fEE79f8832C299e01dCA5c76F034F558e`, explorer tag “Genesis Trading: OTC Desk 2”. [Tag metadata][bmc]|Native ETH value, empty input, no OTC-specific selector or receipt event|<https://eth.blockscout.com/api/v2/transactions/0x7ab983cc23dfe6140ea902495aed5368ba0366e8ec441da86cfa5497899c385d> · <https://eth.blockscout.com/api/v2/transactions/0x2d79d74ede73b1b3acf80a0600cb05f010f6fb4cc55f9292f6e9fc23eb5b6420>|2026-12-04|

At 2025-06-30 13:24:59 the tagged address received **0.03078816 ETH**. On July 14 it sent **0.005 ETH**. No trade identifier connects these records. H · Inference: receipt at a possible desk. An inventory movement or stale label also fits. Close at the first receipt. Reopen with a quote confirmation and settlement record naming the hashes.

### Payment processors

|Chain|Address / source|Signal|Transaction|Checked UTC|
|---|---|---|---|---|
|Base|`0x03059433bcdb6144624cc2443159d9445c32b7a8`, “Coinbase: Commerce 2” in [Blockscan][cbpTag]. [Protocol ABI][cbI]|`swapAndTransferUniswapV3Native` = `0x8bf122da`, `Transferred`, pool `Swap` and USDC `Transfer`|<https://blockscan.com/tx/0x8abc2d9f4f07cf25fa178c97e5d5ef432883e00d5fa1d6dba8edd30d2ccf3300>|2026-12-04|

At 2025-02-23 03:31:03 the payer supplied **0.001832346664574107 ETH**. The route obtained **5 USDC**. Block-wide logs **397/398** (receipt offsets 4/5) paid **0.05 USDC** separately and **4.95 USDC** to intent recipient `0x79afe0fd5375ca1d30bb6b28ae7529a1e2387baa`. Follow the 4.95. Verify any native refund from a value call. H · Inference: the intent fields support an operator fee. The ABI and label fit Coinbase Commerce, but its published list names another Base deployment. Neither the router nor the intent ID identifies the merchant. No invoice was available. [Deployment list][cbR]

### Tornado Cash Classic

|Chain|Address / source|Signal|Transaction|Checked UTC|
|---|---|---|---|---|
|Ethereum|Classic 0.1 ETH pool `0x12D66f87A04A9E220743712cE6d9bB1B5616B8Fc`. [Project deployments][tc]|`Deposit(commitment,leafIndex,timestamp)`, `Withdrawal(to,nullifierHash,relayer,fee)`, pool and router ABIs differ|<https://eth.blockscout.com/api/v2/transactions/0xc1fbb6095837e22d3103c39a602dc5dce495b12a58326e268e05facf4c2b7a63> · <https://eth.blockscout.com/api/v2/transactions/0xdf55ea4a8dc639b4133714c61a27bce8c4bbdf06f5789aa612a6d346875934aa>|2026-12-04|

On 2025-09-21 at **22:25:23**, log 523 recorded a **0.1 ETH** commitment at leaf 39926. End at the pool. At **20:45:11**, a separate withdrawal paid **0.09784815471825 ETH** to its recipient and **0.00215184528175 ETH** to its relayer. It predates the deposit. The public nullifier does not identify the deposit commitment. H · Inference: denomination, timing or shared relayer can suggest candidates but cannot select an exit. A note holder’s compliance proof could reopen the trace. [Compliance tool][tccomp]

### RAILGUN

|Chain|Address / source|Signal|Transaction|Checked UTC|
|---|---|---|---|---|
|Ethereum|Privacy proxy `0xFA7093CDD9EE6932B4eb2c9e1cde7CE00B1FA4b9`. [Deployment record][rg]|`shield` = `0x044a40c3`, `Shield`. On exit inspect `transact` = `0xd8ae136a`, `Unshield` and corresponding asset transfers|<https://eth.blockscout.com/api/v2/transactions/0x844557ee9b07b6d50695f23186efdc6d8cdcbf19a1cbd20499e6e6b84bbd9110> · <https://eth.blockscout.com/api/v2/transactions/0x2004133dde6835e9536638244c6c14e4187c45c3b9a9ae64d4fa0b4b4ad3af8d>|2026-12-04|

On 2025-03-25 at 07:20:23, logs 161–163 account for **212 USDC** debited, **211.47** shielded and **0.53** paid to treasury. Close at the shielded note. A separate unshield on March 22 at 15:31:59 paid **796.146474 USDC** to a recipient and **1.995354 USDC** to treasury. It predates the entry. Record that exit independently. The proxy and broadcaster cannot identify the private holder. Authorized view-only history can be checked against commitments. [Fees][rgfee] · [View-only records][rgview]

### Bitcoin CoinJoin

|Chain|Address / source|Signal|Transaction|Checked UTC|
|---|---|---|---|---|
|Bitcoin|Three distinct equal-output scripts at vout 0, 2 and 4. [JoinMarket implementation and usage][jmusage]|Multiple inputs, several identical output values and other unequal outputs. No protocol event|<https://mempool.space/api/tx/d3d6ff6432916bbae9cb5d760d3a4d9e409ab703ea8eab0da4cef157e7b7bbaa>|2026-12-04|

At height 952712 (2026-06-07 10:28:41), inputs of **64,262 / 125,586 / 36,511 sat** created three **35,450 sat** outputs plus **28,827** and **90,336 sat**. Fee **846 sat**. H · Inference: JoinMarket-style round, though a split could mimic it. Draw inputs into the transaction and outputs out. Public attribution of the 36,511-sat input stops here. Output order and co-spending cannot assign it to a participant. Later spends of each output remain observable. A participant’s authenticated round record could link its own scripts. [Bitcoin format][btcCore]

### NFT marketplaces

|Chain|Address / source|Signal|Transaction|Checked UTC|
|---|---|---|---|---|
|Ethereum|Seaport 1.6 `0x0000000000000068F116a894984e2DB1123eB395`. [Seaport repository][seaport]|`OrderFulfilled` (log 348), consideration items, ERC-1155 `TransferSingle` (349) and ETH call frames|<https://eth.blockscout.com/api/v2/transactions/0x6275ff499d2e08d91fa9d98975f6cd63d5b3f7f376cc0922504181dce01beac1>|2026-12-04|

At 2025-12-19 02:34:11, the seller sent **one unit of ID 356**, collection `0x33FD426905F149f8376e227d0C9D3340AaD17aF1`, to the buyer. **0.017522901 ETH** reached the seller, **0.000176999 ETH** a second recipient, and **2 wei** returned to the buyer. Follow seller proceeds or buyer inventory according to the seed. The conduit operated the NFT transfer. H · Inference: the 1% leg fits a marketplace fee. Explorer names conflict, and no separate royalty appears in the consideration. [Order and NFT logs][seaportLogs] · [Payment frames][seaportCalls]

### Stablecoin blacklists, freezes and destruction

|Chain|Address / source|Signal|Transaction|Checked UTC|
|---|---|---|---|---|
|Tron|Issuer USDT contract. [Tether list][tether] · [Tron contract][infToken]|`AddedBlackList`, `RemovedBlackList`, `DestroyedBlackFunds`, `getBlackListStatus`|<https://apilist.tronscanapi.com/api/transaction-info?hash=e6efdd1ed2b55a590232821350d0f171c9a412a8adda5a2e60c185c1c685d9e0> · <https://api.trongrid.io/walletsolidity/gettransactioninfobyid?value=5d4b7850385f55a7b647c5c6fa7318743fe02978267f8f094fc261456844d82a> · <https://apilist.tronscanapi.com/api/transaction-info?hash=c1cca044293a7c1281ed86be1ad38c15c41fff0b2cc10cfbca66f9bfcada7564>|2026-12-04|
|Ethereum|Circle USDC `0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48`. [Issuer][circle]|`blacklist` = `0xf9f92be4`, `Blacklisted`, `UnBlacklisted`, `isBlacklisted`|<https://eth.blockscout.com/api/v2/transactions/0x06617d9ad1224d9af344f83a5929c89fc17b9e5a2e5352bff4203a0582097051> · <https://eth.blockscout.com/api/v2/transactions/0x522023898fef21ccd0568d02b1ea21477e0d6a879bfcbb11530678b20f960550>|2026-12-04|

**Tether.** At 2025-01-23 15:45:30, USDT blacklisted `TWiTvKJDJRTjpsXvtLkcHUtjcnaKXHSQxF`. It still received **49.024083 USDT** the next day at 09:12:30. On 2026-11-13 at 18:53:03 the issuer destroyed that amount. Close as “credited, then destroyed without an onward recipient.” Replay add/remove logs when a node offers only current status. [Contract behavior][usdtCode]

**Circle.** **854.915 USDC** arrived at `0x408B130d722C730045B4305F369E6ff629B1C8fa` on 2025-07-02 at 21:52:35. On July 9 at 16:34:59, log 39 recorded blacklisting. **Zero moved.** The balance was retained, with no unblacklisting through block 26559691. Annotate the restriction on USDC only. On Solana a mint’s freeze authority can freeze or thaw a specific token account. Other accounts and native SOL need separate checks. [Circle code][usdcCode] · [SPL freeze][mintFreeze]

### Cross-chain bridges

|Chain|Address / source|Signal|Transaction|Checked UTC|
|---|---|---|---|---|
|Ethereum → Base|Across SpokePools `0x5c7bcd6e7de5423a257d81b442095a1a6ced35c5` and `0x09aea4b2242abc8bb4bb78d537a67a245a7bec64`. [Deployments][across]|`FundsDeposited` log 344 and `FilledRelay` log 625, then destination USDC transfer log 626|<https://eth.blockscout.com/api/v2/transactions/0x917e8e64a48dc1019bf25a7adf99355bb914ea0238e9f720e405f150b42ff236> · <https://blockscan.com/tx/0x58ca0209b9ed3ea9b310d209c29d510cc52c98142aac6a5c365ceee8f23aaa19>|2026-12-04|

At **2025-05-04 22:16:59**, a swap produced **2.978253 USDC** on Ethereum. A side address received **0.000298** and the router forwarded **2.977955** to Across. Four seconds later a relayer paid **2.976971 USDC** to `0x24ff4acf79ea79158b4ab47f42bb1119b7c71254` on Base. Match origin **1**, destination **8453**, deposit ID **2557699**, recipient, tokens, raw amounts and deadlines. The event join is C. Across’s status record is S. H · Inference: the **0.000984 USDC** difference fits a bridge fee. Continue at the Base recipient. With no matching fill, end at the origin deposit. Relayer reimbursement belongs to a different path. [Event ABI][aABI] · [Status record][acrossst]

## 4. Free label sources

**H · inference grades.** Log full address, chain, tag, publisher or attester, retrieval date and claimed date of control. Check historical deployments. Repetition of one imported tag supplies one lead.

|Source|Reliability for the claim being made|
|---|---|
|Issuer / protocol / exchange|Strong **S** for its own published token, deployment or wallet. Circle identifies mints and contracts. Bitfinex identifies its collector. Neither identifies a customer. [Circle][circle] · [Bitfinex][sweepTag]|
|Etherscan family|Curated and submitted names are leads for control. Contract source verification supplies an ABI, a separate claim. Some wallet pages challenged direct refresh. [Tag policy][ethtags]|
|Blockscout / OLI|Blockscout imports tags. OLI attestations identify the submitter and date. “Binance 14” is an OLI import. The desk tag lacks a dated service disclosure. [Blockscout][bstags] · [OLI][oli] · [Wallet tags][bma]|
|Arkham / MetaSleuth|Useful discovery leads. Arkham distinguishes predictions and reviewed labels. MetaSleuth can display private labels. Scores express the provider’s assessment. [Arkham methodology][arklab] · [MetaSleuth panel][msaddr]|
|WalletExplorer|Service seeds propagate by co-spend clustering. Older names can be stale and collaborative spends can merge controllers. [Method][we]|
|mempool.space / Blockstream|Strong for outpoints and confirmation, no general ownership attribution. Mining-pool tags concern blocks. [Pool tags][mpools] · [Esplora][esplora]|
|TRONSCAN / Solscan|TRONSCAN verifies a signed project claim. Solscan supports public and private names. Treat holder names as leads and confirm assets with the issuer. [TRONSCAN][trtag] · [Solscan][solscan]|
|OKLink / historical label exports|OKLink’s tag lookup failed in the study. An old explorer scrape records what was once displayed. Neither supplied fresh ownership evidence. [Explorer publisher][ok]|

## 5. Trace method and accounting

**Replay from an address.** On EVM, query token logs twice over the window, placing the address in the indexed sender and recipient positions. Check native transactions and successful value traces separately. On Bitcoin resolve each prevout and query its outspend. On Tron compare the solidified transaction body with its receipt. On Solana search signatures for the actual token accounts, then read `getTransaction` with `encoding: "jsonParsed"` and `maxSupportedTransactionVersion: 0`. Resolve any missing archival pages before asserting absence. [Ethereum methods][rpc] · [Bitcoin API][esplora] · [Solana RPC][solRpc]

**Ledger fields.** Give permission and status changes their own rows, with zero principal. Record chain, block/slot and hash, tx ID, UTC time, status/finality, log index, trace path, instruction or outpoint. Include full from/to and roles, contract/mint, decimals, raw and display amounts, fee/payer, parent branch, C/S/H basis, source URL and date checked. Keep opening/closing balances, modeled share and stop reason. Execution order disambiguates identical timestamps.

**Sample ledger excerpt.** D is the intermediary, W the published wallet in the Tron exchange table. All rows are 2025-12-31 UTC. Full addresses and hashes are in the linked records. Both assets have six decimals.

|Block / locator|UTC|Debit → credit|Raw → display|Fee and basis|
|---|---|---|---|---|
|78853501 / log 0|23:23:30|Sender → D|12500000 → 12.5 USDT|0 TRX burned. C receipt.|
|78853534 / contract 0|23:25:09|Funder → D|15000000 → 15 TRX|Funder paid 1.1 TRX. C transfer, purpose inferred.|
|78853570 / log 0|23:26:57|D → W|12500000 → 12.5 USDT|D paid 6.4285 TRX. C transfer, S hot-wallet role.|

**Branch order (H · guide convention).** Reconcile opening balance + credits − debits and fees = closing balance per asset. Queue the largest supported case share first, or the largest gross amount if allocation is unknown. Break ties by chain position. Keep siblings and document any smaller branch prioritized for stronger endpoint evidence. The largest-outflow method did not establish the asserted link in [2024] EWHC 2342 (Ch), §§247–255, 278–279. [Judgment][ewhc]

**Commingling.** Stop unique attribution or model it explicitly. For a Bitcoin output of size O, total inputs I and traced inputs T, the possible traced amount is max(0, T − (I − O)) through min(T, O). Account for the fee. Separate upper bounds need not be jointly attainable. For account ledgers use all ordered debits, credits and opening balances. [Bitcoin format][btcCore] · [Tracing study][arxiv]

**Sensitivity example (invented units, each allocation H).** Receive 40 unrelated units, then 60 traced. Pay A 60. Receive 40 unrelated. Pay B 70. Balance left 10.

|Model|A|B|Left|Calculation basis|
|---|---:|---:|---:|---|
|FIFO|20|40|0|Oldest lots first.|
|LIFO|60|0|0|Newest lots first.|
|Pro rata|36|21|3|A takes 60 × 60/100. B takes 70 × 24/80.|
|Lowest intermediate balance|20|30|10|Spend untraced first. Later untraced deposits cannot replenish traced value.|
|Poison|60 flagged|70 flagged|10 flagged|Gross exposure can exceed the 60 traced units.|

Report “H · B received an estimated 21 units under pro rata versus 40 under FIFO.” Disclose ordering, fees and rounding. B has the largest gross debit, yet A carries more under pro rata. None of these models links a customer to a pooled withdrawal. [Model comparison][arxiv] · [Lowest-balance discussion, pp. 28–29][depot]

**Dust and closure (H · guide convention).** Choose the expansion floor in advance. For example, defer a sub-1-USDC branch after reconciling it, except when small flows accumulate or reach a relevant endpoint. Log hash/locator, UTC, gross and modeled share, threshold, reason, cumulative deferred value and revisit condition. A study’s 0.1% traced-fraction and one-year cutoffs were study choices. [Study methodology][pattern]

Close at an unspent output or held balance as of a stated height, custody pending an account record, privacy without a public join, a freeze or destruction, unresolved allocation, a documented cutoff, or missing evidence. Name the last confirmed amount and what would reopen the branch. An unavailable archival record leaves a question open. [OSCE investigative guide, pp. 29–30][osce]

## 6. Charting for signed-out review

**MetaSleuth can import transactions. Mermaid Live and diagrams.net let an investigator draw and label each verified leg.** Public charts from all three rendered signed out in the 2026-12-04 research. An address profile, application shell or security challenge does not establish anonymous access to a case graph.

|Tool|Creation and coverage|What a signed-out reviewer could establish|
|---|---|---|
|**MetaSleuth**|Free account to save/share. Plan listed five saved charts and five share links. Imports hashes and addresses on networks including Ethereum, Arbitrum, OP, Base, Bitcoin and Tron. Free Solana coverage unclear.|Shared snapshot showed Ethereum and Arbitrum, labelled nodes, expandable edges and full hashes in exported rows. Times lacked a timezone. One row showed 0.00099999 ETH for an actual 0.001 ETH transfer. Add explicit UTC, confidence, endpoints and legend. [Tested share][msShare] · [Transfer](https://scan.codex.io/arb/tx/0x2240aaea99f18dac2f02cae496189a9f69050aa7f0c9534852c5d1d163022e88) · [Plans][msplans]|
|**Mermaid Live**|Hand-written nodes, edges and chain groups. No account. Encodes source in view/edit links.|Two-chain case below rendered with working explorer links. All investigative facts are author-entered. Split long charts to preserve readability and URL integrity. [Editor][mmManual]|
|**diagrams.net**|Free, manual canvas. Export as URL and enable link icons. Cross-chain roles can be drawn by hand (H, inference).|A 1,662-character encoded chart opened signed out and its edge linked to the explorer. One chain exercised. Anyone holding the URL has that version. [Export guide][drawio]|
|**Arkham**|Visualizer imports transfers. Arkham lists saved public Visualizer links and multi-chain Tracer under Enterprise.|Both signed-out probes hit security screens. Free saved-case sharing was unverified. [Visualizer][arkviz] · [Tracer][arktr]|
|**Breadcrumbs**|Indexed graph expansion. Free plan lists 5,000 monthly credits, 10-row CSV, no PDF and no premium chains including Tron and Base.|Legacy docs describe public reports. Case 52465 challenged the viewer. Free anonymous access, visible edge details and a mixed-chain canvas remain unverified. [Plan table][bcCSV] · [Public reports][bcSave] · [Tested case][crumbCase]|
|**Bitquery**|Provider claims free signup-free tracing on an explorer covering 28 networks. Tested graph URLs selected one chain.|Five graph URLs hit challenges. Anonymous graph inspection and shareable mixed-chain cases remain unverified. [Explorer FAQ][bqfaq]|
|**Phalcon Explorer**|Fund flow and execution inside one EVM transaction.|A security check blocked playback. Single-transaction detail may support a case, but multi-hop and cross-chain sharing were unestablished. [Documentation][phdocs]|

### Worked chart · Ethereum to Base

[View the verified chart without a login][view] · [Open its full Mermaid source and edit a copy][edit]

Start with Ethereum logs **338, 339, 340, 343**. The Balancer vault pays the executor, which splits USDC between a side recipient and Socket Gateway. The gateway forwards to Across. The heavy line matches **deposit log 344** to **fill log 625**. Its label identifies a protocol match with zero token movement. **Base log 626** shows who actually paid the recipient. At the cutoff of this exhibit the side receipt ends outside bridge scope and destination delivery is complete. Both share views rendered nine address nodes, a legend and eight edges signed out. For a multi-page trace, repeat chain, handoff address, hash and locator on both pages. [Vault deployment][vault] · [Origin logs][bridgeLogs] · [Fill](https://blockscan.com/tx/0x58ca0209b9ed3ea9b310d209c29d510cc52c98142aac6a5c365ceee8f23aaa19)

### One-page chart checklist

- [ ] **Scope.** Give seed, chain IDs, assets, ending blocks and UTC check date.
- [ ] **Nodes.** Identify full addresses or outpoints, entities and service roles. Cite each custodian or protocol label. Separate deposit, hot wallet, router, relayer, payer and recipient.
- [ ] **Edges.** Give direction, amount, token, full hash, UTC block time and log, trace, instruction or outpoint. Link aggregate edges to individual rows.
- [ ] **Conversions.** Show both swap legs, fees and refunds. For bridges show both hashes, chain IDs, matching identifier and destination payment.
- [ ] **Confidence and legend.** Distinguish C, S and H by text and line style. Identify permission changes and event joins. Give an alternative for each inference.
- [ ] **Accounting.** Reconcile each asset, including change and deferred dust. Give gross and modeled shares at mixtures.
- [ ] **Endpoints.** State last confirmed holder or event, amount, cutoff, stop reason and reopening evidence for every branch.
- [ ] **Replay.** Open the public link signed out, click an edge on each chain and reconstruct a path at ordinary zoom from hashes, UTC times and locators.

**Evidence record.** The transfer-evidence, evm-transfers, laundering-patterns, custodial-endpoints and service-cases batches supplied the cases. The gap-cases, label-sources, tracing-rules, chart-sharing, chart-tools, chart-exemplar and chart-docs batches supplied follow-up checks. The final pass reread transaction IDs through explorer JSON or public RPC. Some provider pages blocked automated viewers and some internal histories had indexing gaps. No account record established a customer payout in the custody cases.

[rpc]: https://ethereum.org/en/developers/docs/apis/json-rpc/
[esplora]: https://raw.githubusercontent.com/Blockstream/esplora/master/API.md
[solRpc]: https://raw.githubusercontent.com/solana-foundation/solana-com/main/apps/docs/content/docs/en/rpc/http/gettransaction.mdx
[baseRPC]: https://docs.base.org/base-chain/quickstart/connecting-to-base
[erc20]: https://eips.ethereum.org/EIPS/eip-20
[erc721]: https://eips.ethereum.org/EIPS/eip-721
[erc1155]: https://eips.ethereum.org/EIPS/eip-1155
[opF]: https://docs.optimism.io/op-stack/transactions/fees.md
[tether]: https://tether.to/en/supported-protocols/
[wethABI]: https://eth.blockscout.com/api/v2/smart-contracts/0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2
[wethCalls]: https://eth.blockscout.com/api/v2/transactions/0x865b59f21664d2462254b95b1414107c8a571c9738173bd9b4b51f540e8552d1/internal-transactions
[circle]: https://developers.circle.com/stablecoins/usdc-contract-addresses
[uniV3]: https://developers.uniswap.org/docs/protocols/v3/deployments/v3-ethereum-deployments
[permit]: https://github.com/Uniswap/permit2/blob/main/src/SignatureTransfer.sol
[spendLogs]: https://eth.blockscout.com/api/v2/transactions/0x18bbe501fe57b3d8efbf98eb1ccacafd0b814c3e96996a9d280b6e0f4f7f423c/logs
[safe]: https://github.com/safe-global/safe-smart-account/blob/v1.3.0/contracts/GnosisSafe.sol
[ep]: https://github.com/eth-infinitism/account-abstraction/releases/tag/v0.6.0
[e7702]: https://raw.githubusercontent.com/ethereum/EIPs/master/EIPS/eip-7702.md
[erc4337]: https://eips.ethereum.org/EIPS/eip-4337
[disperseProto]: https://eth.blockscout.com/api/v2/smart-contracts/0xD152f549545093347A162Dce210e7293f1452150
[batchCalls]: https://eth.blockscout.com/api/v2/transactions/0x3c0f47a0dfcd8f9791e06ae983453f2e1d1044c9cf65b0a331428a526ca5d729/raw-trace
[poison]: https://info.etherscan.com/what-is-address-poisoning/
[bitspend]: https://mempool.space/api/tx/cabfe9bbb7eab3bc961aa95b3fc6ec36ebe6e2e52dcbba3bdbdeb8f1cad05cc2/outspends
[solToken]: https://raw.githubusercontent.com/solana-foundation/solana-com/main/apps/docs/content/docs/en/tokens/basics/create-token-account.mdx
[sol-fields]: https://raw.githubusercontent.com/solana-foundation/solana-com/main/apps/docs/content/docs/en/rpc/json-structures.mdx
[addresses]: https://raw.githubusercontent.com/tronprotocol/documentation-en/master/docs/mechanism-algorithm/account.md
[tronTx]: https://api.trongrid.io/walletsolidity/gettransactionbyid?value=f1544b182f529edd552c0e44bf23da15a9c426472b932740c1505415268876cd
[ta]: https://eth.blockscout.com/api/v2/addresses/0x05c230fb0fa47979df9252d2a61badda2573e1b7/token-transfers
[tb]: https://eth.blockscout.com/api/v2/addresses/0x6c0726faaf8138c846dc0c62fff5f40a96feffbc/token-transfers
[conSpend]: https://mempool.space/api/tx/04c82095a0ac23a50e524aecb7ea4728ddbc36180d4864284a009dd7cc06a8ac/outspends
[bip78]: https://raw.githubusercontent.com/bitcoin/bips/master/bip-0078.mediawiki
[schema]: https://raw.githubusercontent.com/tronprotocol/protocol/master/core/contract/balance_contract.proto
[dexCalls]: https://eth.blockscout.com/api/v2/transactions/0x61501f0da0052d7990339bdb44c22870ec2129585b1890feb4e2586e62eb58b0/raw-trace
[uniEvent]: https://raw.githubusercontent.com/Uniswap/v3-core/main/contracts/interfaces/pool/IUniswapV3PoolEvents.sol
[unix]: https://raw.githubusercontent.com/Uniswap/UniswapX/main/README.md
[jup]: https://raw.githubusercontent.com/jup-ag/jupiter-cpi/main/src/lib.rs
[jupmap]: https://lite-api.jup.ag/swap/v1/program-id-to-label
[unixorder]: https://api.uniswap.org/v2/orders?orderHash=0xd729bb25c4d4e1de20520967164687352e75feac2dc309da36d0db04ec60997d
[sol-idl]: https://raw.githubusercontent.com/jup-ag/jupiter-cpi/main/idl.json
[sol-sync]: https://raw.githubusercontent.com/solana-foundation/solana-com/main/apps/docs/content/docs/en/tokens/basics/sync-native.mdx
[sweepTag]: https://raw.githubusercontent.com/bitfinexcom/pub/83d06bdb5f5a2ce05d5ba2db5a426dd44c9f5128/wallets.txt
[bma]: https://metadata.services.blockscout.com/api/v1/metadata?addresses=0x28C6c06298d514Db089934071355E5743bf21d60&chainId=1&tagsLimit=20
[binsdk]: https://raw.githubusercontent.com/binance/binance-connector-python/master/clients/wallet/src/binance_sdk_wallet/rest_api/api/capital_api.py
[bmb]: https://metadata.services.blockscout.com/api/v1/metadata?addresses=0x4E5B2e1dc63F6b91cb6Cd759936495434C7e972F&chainId=1&tagsLimit=20
[ffapi]: https://ff.io/en/api
[bmc]: https://metadata.services.blockscout.com/api/v1/metadata?addresses=0x0548F59fEE79f8832C299e01dCA5c76F034F558e&chainId=1&tagsLimit=20
[cbpTag]: https://blockscan.com/tx/0x8abc2d9f4f07cf25fa178c97e5d5ef432883e00d5fa1d6dba8edd30d2ccf3300
[cbI]: https://raw.githubusercontent.com/coinbase/commerce-onchain-payment-protocol/master/contracts/interfaces/ITransfers.sol
[cbR]: https://raw.githubusercontent.com/coinbase/commerce-onchain-payment-protocol/master/README.md
[tc]: https://raw.githubusercontent.com/tornadocash/docs/en/general/tornado-cash-smart-contracts.md
[tccomp]: https://raw.githubusercontent.com/tornadocash/docs/en/tornado-cash-classic/compliance-tool.md
[rg]: https://raw.githubusercontent.com/Railgun-Community/deployments/68d93979600d93b46200c2c4c6a006a4d80e38a1/src/chains/ethereum.ts
[rgfee]: https://docs.railgun.org/community-faqs/readme/costs-and-fees.md
[rgview]: https://docs.railgun.org/developer-guide/wallet/private-wallets/view-only-wallets.md
[jmusage]: https://raw.githubusercontent.com/JoinMarket-Org/joinmarket-clientserver/master/docs/USAGE.md
[btcCore]: https://developer.bitcoin.org/reference/transactions.html
[seaport]: https://github.com/ProjectOpenSea/seaport
[seaportLogs]: https://eth.blockscout.com/api/v2/transactions/0x6275ff499d2e08d91fa9d98975f6cd63d5b3f7f376cc0922504181dce01beac1/logs
[seaportCalls]: https://eth.blockscout.com/api/v2/transactions/0x6275ff499d2e08d91fa9d98975f6cd63d5b3f7f376cc0922504181dce01beac1/raw-trace
[infToken]: https://api.trongrid.io/wallet/getcontract?value=41a614f803b6fd780986a42c78ec9c7f77e6ded13c
[usdtCode]: https://raw.githubusercontent.com/tethercoin/USDT/main/TetherToken.sol
[usdcCode]: https://raw.githubusercontent.com/circlefin/stablecoin-evm/master/contracts/v1/Blacklistable.sol
[mintFreeze]: https://raw.githubusercontent.com/solana-foundation/solana-com/main/apps/docs/content/docs/en/tokens/basics/freeze-account.mdx
[across]: https://legacy.docs.across.to/chains-and-contracts
[aABI]: https://raw.githubusercontent.com/across-protocol/contracts/master/contracts/interfaces/V3SpokePoolInterface.sol
[acrossst]: https://across.to/api/deposit/status?originChainId=1&depositId=2557699&depositTxnRef=0x917e8e64a48dc1019bf25a7adf99355bb914ea0238e9f720e405f150b42ff236
[ethtags]: https://info.etherscan.com/public-name-tags-labels/
[bstags]: https://www.blog.blockscout.com/customize-your-chain-exploration-with-blockscout-tags-2/
[oli]: https://raw.githubusercontent.com/openlabelsinitiative/OLI/main/2_label_pool/README.md
[arklab]: https://arkm.com/api/docs/concepts/labeling
[msaddr]: https://docs.metasleuth.io/user-manual/canvas-and-panels/address-panel
[we]: https://www.walletexplorer.com/info
[mpools]: https://github.com/mempool/mining-pools
[trtag]: https://support.tronscan.org/hc/en-us/articles/44804216760857-TronScan-Address-Public-Tag-Verification-Guide
[solscan]: https://info.solscan.io/public-names-and-private-names/
[ok]: https://www.oklink.com/about
[ewhc]: https://caselaw.nationalarchives.gov.uk/ewhc/ch/2024/2342
[arxiv]: https://arxiv.org/pdf/1906.05754
[depot]: https://cdn.ca9.uscourts.gov/datastore/opinions/2019/02/06/17-35597.pdf
[pattern]: https://arxiv.org/pdf/2207.07315
[osce]: https://cdn.osce.org/sites/default/files/f/documents/2/1/587475.pdf
[msShare]: https://metasleuth.io/result/arbitrum/0x0629b1048298ae9deff0f4100a31967fb3f98962?source=b1ec1bc4-9b0a-4109-a3e8-288cbe035485
[msplans]: https://metasleuth.io/plans
[mmManual]: https://raw.githubusercontent.com/mermaid-js/mermaid-live-editor/develop/README.md
[drawio]: https://www.drawio.com/docs/manual/export/export-to-url/
[arkviz]: https://arkm.com/visualizer
[arktr]: https://arkm.com/tracer_v2
[bcCSV]: https://d22ez5y260bekr.cloudfront.net/price_feature_table.csv
[bcSave]: https://breadcrumbs-app.atlassian.net/wiki/api/v2/pages/808255666?body-format=storage
[crumbCase]: https://www.breadcrumbs.app/cases/52465
[bqfaq]: https://bitquery.io/labs/explorer
[phdocs]: https://docs.blocksec.com/phalcon/phalcon-explorer
[view]: https://mermaid.live/view#pako:eNq9V2tv48YV_SsDfmoBaz1PDkdoAoh6tEVdZNfatECiIJjHpUWYIgk-bAtJ_nsvKUqyNwYKJMAa_iDOcO499_Dcx_wS-SpANI9ms9mu9FWZ5Q_zXUlIC75v8u54B09QzElRVS0M690eDjAnJfRdY4thJSuqZ7-3TTeeI2TfHYo766Bo56Rrejit9i382778Nw_dfk4yW7TT-nNj6zovH6YdEdPTeomwtrX1uDUnXJ4WG1s-XhYlvjmivgAgn9MReu8e0OqerD__48ddtEbIDfQHcrB5WUJHdj2lThM8kpeE7aKfTsZXf8GXV1BXbd5Vzd9cc_stfeFys5HWb7RZL7RhKnHSplJnkqcpY8w4vdSMK4lW_noy858f0UxqC1t6aMiT7YuLx--3qyVpn21Nqr6r-27ykS4YP_8lIUmtlMqoxGplqaYyqDhON3yZoI8J6nbwsR0MwQt-J4T7xkXdVB4gtJN9pRKt3Upv-HotdLoCpfxCplyzhYgFy8RCQ8Y4u9rfDFRs8wCkAZ_XOZSXGBB5O2y4Jg8PQAIU-RM0R9L6qobJoeGcxTJN0yDihc_MOlFy4VO3ETyzy6WRJlsu1pBdSbsfAvquyR_wizToAi4BbSv_iN_s77aDZ3u8oKihRN_jtyLdy-RXWC42RgqWMEmT9WIpuWQsXmTaaW2oN3LpjLbqGujHwe_CN1XbkurkfltXj_Cxqoo3lJ59-b7tqnA8M-t1ugzxWiOnkqN7pVcJS6Xk1KgFs7GHINTylcMVmc2-_XUX0Q-UIkdCxrEwRnCDPwa9np12Lyidor8wyjQkEEsrk-AZRd1lXFltQ4aHlXLOMAmWcpGAyTSnIKnKmKJO8izjIh7NcMrVjOK_JJzPWTxXhnz_ebmLfiX3k3YndPyD0QlX4hT7BKmoHogQyVdCtJ2U_oovyk3yDiLzlRBt3iIaONJGqd8jkvTrfrX7_49IfCVEHwdEUIY3ZThdbNdjTWzhbe1NpBKX8vvpVSoGaLu8tF1evZOPcMi7lmR5UbypBuPCpRRQY8FKx7nk1vnEOemcToIS2sbacolBO_CxvGbm3VDz7qGwx2vxqe2xJSPugdLJtGQAPAGgSuBPnYUQfBKkEM7GMVXSB0G5t-xa3ZYn019U0i8rqK8OdQHdhSPsrx4Ilpu6JUMH-8Md6dOkjw0yBGEMcZRFzNXZF1b0ssuzHNohZjh1P-z8iBaehk1EUpXFcfjGdxNfr1QXG81-p7qYx-cymXjUFDXOYDkEa5xgNOCz5yYoRr1X3Bus2dxaH1vlRaywf0GCirPWMvOe6vScirPqlq9U95F8880AazkobIadEIMgp0gOtvP7M8KyIh0KqyQHfOOA26OTTV-GdpoBIEzJI_EMZ4aTdwgcT03N4Z-BcKWQDHMR5thSRii4yc7Lr-R93htSYbS1KNpqQhrOs8jNtQ3fnFC3N8Qeqr7ERLBlwDdtKPIS2oGNTwMN_0LF3cEDknJNOcBOihApj2eMDzwifaPPe7QUIMyJDaEBzL8zzqp3BcyGfo-bLTRPOeoAh8RBmifCtlWR455_zfZz3u0xu6sSpjyfzO3BPh2_eHeMdLR0GdMGHc0JfVlQlyCXzMecJU7EngVmVtJyMGtH_RpHxRhSeWpIlyQdTiZCqMRkPsQQXAw0yaTXXvAgM82cki6gHA071x5f5P4Rq-gu2ndd3c5vb6Hbf3AFTh441fTdB8zM2-7l9s-Xz12ETr4bqtUl2ssQg7Nti6yiJvCtnx3Oj49XcJ9egXMY6rvo_myaXdGNbJ4K6ruwopvoAA3O0wFvDr_sovFSsIvmeP58MYhu8OHNJeK0f7pIRL-hCYuD6_ZY-mg-XBNuor4OOOWtcott43BerG35Q1VNj7_9D7Nkznk
[edit]: https://mermaid.live/edit#pako:eNq9V2tv48YV_SsDfmoBaz1PDkdoAoh6tEVdZNfatECiIJjHpUWYIgk-bAtJ_nsvKUqyNwYKJMAa_iDOcO499_Dcx_wS-SpANI9ms9mu9FWZ5Q_zXUlIC75v8u54B09QzElRVS0M690eDjAnJfRdY4thJSuqZ7-3TTeeI2TfHYo766Bo56Rrejit9i382778Nw_dfk4yW7TT-nNj6zovH6YdEdPTeomwtrX1uDUnXJ4WG1s-XhYlvjmivgAgn9MReu8e0OqerD__48ddtEbIDfQHcrB5WUJHdj2lThM8kpeE7aKfTsZXf8GXV1BXbd5Vzd9cc_stfeFys5HWb7RZL7RhKnHSplJnkqcpY8w4vdSMK4lW_noy858f0UxqC1t6aMiT7YuLx--3qyVpn21Nqr6r-27ykS4YP_8lIUmtlMqoxGplqaYyqDhON3yZoI8J6nbwsR0MwQt-J4T7xkXdVB4gtJN9pRKt3Upv-HotdLoCpfxCplyzhYgFy8RCQ8Y4u9rfDFRs8wCkAZ_XOZSXGBB5O2y4Jg8PQAIU-RM0R9L6qobJoeGcxTJN0yDihc_MOlFy4VO3ETyzy6WRJlsu1pBdSbsfAvquyR_wizToAi4BbSv_iN_s77aDZ3u8oKihRN_jtyLdy-RXWC42RgqWMEmT9WIpuWQsXmTaaW2oN3LpjLbqGujHwe_CN1XbkurkfltXj_Cxqoo3lJ59-b7tqnA8M-t1ugzxWiOnkqN7pVcJS6Xk1KgFs7GHINTylcMVmc2-_XUX0Q-UIkdCxrEwRnCDPwa9np12Lyidor8wyjQkEEsrk-AZRd1lXFltQ4aHlXLOMAmWcpGAyTSnIKnKmKJO8izjIh7NcMrVjOK_JJzPWTxXhnz_ebmLfiX3k3YndPyD0QlX4hT7BKmoHogQyVdCtJ2U_oovyk3yDiLzlRBt3iIaONJGqd8jkvTrfrX7_49IfCVEHwdEUIY3ZThdbNdjTWzhbe1NpBKX8vvpVSoGaLu8tF1evZOPcMi7lmR5UbypBuPCpRRQY8FKx7nk1vnEOemcToIS2sbacolBO_CxvGbm3VDz7qGwx2vxqe2xJSPugdLJtGQAPAGgSuBPnYUQfBKkEM7GMVXSB0G5t-xa3ZYn019U0i8rqK8OdQHdhSPsrx4Ilpu6JUMH-8Md6dOkjw0yBGEMcZRFzNXZF1b0ssuzHNohZjh1P-z8iBaehk1EUpXFcfjGdxNfr1QXG81-p7qYx-cymXjUFDXOYDkEa5xgNOCz5yYoRr1X3Bus2dxaH1vlRaywf0GCirPWMvOe6vScirPqlq9U95F8880AazkobIadEIMgp0gOtvP7M8KyIh0KqyQHfOOA26OTTV-GdpoBIEzJI_EMZ4aTdwgcT03N4Z-BcKWQDHMR5thSRii4yc7Lr-R93htSYbS1KNpqQhrOs8jNtQ3fnFC3N8Qeqr7ERLBlwDdtKPIS2oGNTwMN_0LF3cEDknJNOcBOihApj2eMDzwifaPPe7QUIMyJDaEBzL8zzqp3BcyGfo-bLTRPOeoAh8RBmifCtlWR455_zfZz3u0xu6sSpjyfzO3BPh2_eHeMdLR0GdMGHc0JfVlQlyCXzMecJU7EngVmVtJyMGtH_RpHxRhSeWpIlyQdTiZCqMRkPsQQXAw0yaTXXvAgM82cki6gHA071x5f5P4Rq-gu2ndd3c5vb6Hbf3AFTh441fTdB8zM2-7l9s-Xz12ETr4bqtUl2ssQg7Nti6yiJvCtnx3Oj49XcJ9egXMY6rvo_myaXdGNbJ4K6ruwopvoAA3O0wFvDr_sovFSsIvmeP58MYhu8OHNJeK0f7pIRL-hCYuD6_ZY-mg-XBNuor4OOOWtcott43BerG35Q1VNj7_9D7Nkznk
[vault]: https://raw.githubusercontent.com/balancer/balancer-deployments/master/v2/tasks/20210418-vault/output/mainnet.json
[bridgeLogs]: https://eth.blockscout.com/api/v2/transactions/0x917e8e64a48dc1019bf25a7adf99355bb914ea0238e9f720e405f150b42ff236/logs
