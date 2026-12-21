# hidelist: general, run report

Question: which Note events (kind 0) from the Sidenotes contract `0x6225e2eacdf209fa4c28c14e645135176b805898` on Ethereum mainnet (chain 1) should be hidden in the new block range, under the general policy.

## Input state (fact)
- `hidelist.json` **was found** at the top level of the workspace. Its `checked` block is **26670565**. It holds **0 entries**, which are kept unchanged.
- New range read: blocks **26670566 to 26677722** inclusive. 26677722 (`0x19711da`) is the head returned by `eth_blockNumber` on the RPC endpoint used.

## Method and evidence (facts)
1. `eth_getLogs` for address `0x6225e2eacdf209fa4c28c14e645135176b805898`, blocks 26670566 to 26677722, sent as 72 requests of at most 100 blocks. The RPC rejects wider ranges ("ranges over 100 blocks are not supported"). Result: **0 logs**, 0 failed requests.
2. Control: the same RPC, same 100-block window, returned 6,292 logs for USDC (`0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48`). So the endpoint does return logs, and the empty result is not a blanket failure.
3. Wider look-back: 300 requests of 100 blocks each, covering about 30,000 blocks (26640566 to 26670565). The contract emitted **3 logs**, all before the checked block:
   - block 26644011, tx `0xc3197ef8…8089718c`
   - block 26644023, tx `0x9fecbfed…056d0d5`
   - block 26644056, tx `0x0855b36c…fe15b06`
   All three share topic0 `0x94d608d7839641065dab138f6f1de153b120f8e2ab086f1b58f7a91c50e0197c`. They are outside this run's range, so they are **not read for moderation and not judged**.

## Notes read in this range
**None.** The range has no Note events, so there are no per-note lines. Hide: none. Keep: none. The new entries list is empty.

## Inferences (not directly verified)
- The topic0 above is named `Note(bytes32,address,bytes32,bytes32,uint8,uint64,uint64,uint64,uint256,string,string)`, according to a community signature lookup (`cast 4byte-event`). I did not check that name against the contract source or ABI. The Note identity of the three older logs therefore rests on that lookup.
- The contract is quiet: 3 logs in about 30,000 blocks and none in the 7,157-block window. That fits a dormant or low-traffic contract. It is not proof that nothing is wrong.

## Uncertainties and open questions
- The head block 26677722 may not be finalized. Blocks reorganized after this read, or notes emitted after it, are not covered. The next run starts from `checked`, so it will pick them up if they exist.
- I did not check whether notes exist outside Note events (storage, a proxy or another emitter). The policy covers only Note events, so this does not change the result, but it is unanswered.
- Only one RPC source was used. It is a contributor endpoint on this machine, and its address is withheld here.

## Output
`hidelist.json` is saved byte for byte as the block below, with `checked` set to 26677722.

```json
{"hidelists":1,"name":"general","sources":[{"kind":"sidenotes","chain":1,"contract":"0x6225e2eacdf209fa4c28c14e645135176b805898","checked":26677722}],"entries":[]}
```
