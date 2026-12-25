# General Sidenotes hidelist

**Existing list:** `hidelist.json` was found. Its checked block was **26,699,222**, and it contained no hide entries.

**Observed facts:** The [verified Sidenotes ABI](https://sourcify.dev/server/v2/contract/1/0x6225e2eacdf209fa4c28c14e645135176b805898?fields=abi) defines `Note(bytes32,address,bytes32,bytes32,uint8,uint64,uint64,uint64,uint256,string,string)`; its event topic is `0x94d608d7839641065dab138f6f1de153b120f8e2ab086f1b58f7a91c50e0197c`. Ethereum mainnet `eth_getLogs` queries for that topic and contract covered every block from **26,699,223 through 26,706,353** in 15 contiguous batches and returned **zero events**. The [observed head block 26,706,353](https://etherscan.io/block/26706353) had hash `0x223caf9a2503e80fe40497666216f4d2827ec61a3d081dc42c887bb638c522a2` and timestamp 2026-12-25 09:01:35 UTC. At that block, `lastGlobal()` returned 26,695,874, before the previous checked block. These observations can be reproduced through [Ethereum mainnet JSON-RPC](https://ethereum-rpc.publicnode.com).

**New kind-0 notes:** None. There are no new note lines or hide decisions. The prior entries remain unchanged.

**Inference and limit:** The empty event result and `lastGlobal()` agree that there were no new notes in the scanned range. Blocks after 26,706,353 and any later chain reorganization are outside this observation. **Unanswered questions:** none.

```json
{"hidelists":1,"name":"general","sources":[{"kind":"sidenotes","chain":1,"contract":"0x6225e2eacdf209fa4c28c14e645135176b805898","checked":26706353}],"entries":[]}
```
