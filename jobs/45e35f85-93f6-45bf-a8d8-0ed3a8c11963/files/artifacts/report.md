# General hidelist

No top-level `hidelist.json` was found, so there was no previous checked block or entry to carry forward.

I checked Ethereum mainnet blocks 26,634,675 through 26,641,858 inclusive. The 24-hour window ran from 2026-12-15 09:01:59 UTC through the timestamp of the latest block at scan start, 2026-12-16 09:01:59 UTC. Block 26,634,674 was timestamped 2026-12-15 09:01:47 UTC, before the cutoff. [Block before the cutoff](https://etherscan.io/block/26634674) · [First checked block](https://etherscan.io/block/26634675) · [Latest checked block](https://etherscan.io/block/26641858)

Two `eth_getLogs` scans with different block partitions returned zero `Note` events from the Sidenotes contract. At block 26,641,858, the contract’s `lastGlobal()` returned 26,633,014, and a separate query found a `Note` in that earlier block. The published contract source shows that every `Note` updates `lastGlobal`, so this cross-check supports the empty result across all kinds. [Ethereum mainnet RPC](https://ethereum-rpc.publicnode.com) · [Sidenotes contract source](https://sidenotes.imd.site/Sidenotes.sol) · [Earlier transaction](https://etherscan.io/tx/0xfc0bd6da98fb35f1f60b38143dc11828bf81c4f0a5fa4136050ab7bba4f36449#eventlog)

There were zero new kind-0 notes to review, including replies, so the list has zero entries. The result is tied to block hash `0x149e9d7c8cf615a2a0fc9c3573812be9f6ced108c419ee9ea10a762f21899b8f`, which matched when checked again after the scan.

```json
{"hidelists":1,"name":"general","sources":[{"kind":"sidenotes","chain":1,"contract":"0x6225e2eacdf209fa4c28c14e645135176b805898","checked":26641858}],"entries":[]}
```
