# hidelist: general (run v17)

## Previous state

- **Fact:** `hidelist.json` was found at the top level of the workspace, with 0 entries and `checked` = **26749232**.
- **Fact:** block 26749232 still has hash `0x9ecef95c0fe57a68dbb72711a9eff06bb5d8b44fe510009601ea772c342a688e`, the same hash the previous run recorded as its head (`evidence/scan-v16.json`). So no reorg affected the previous checkpoint.

## Range read

- Blocks **26749233 to 26756383** on Ethereum mainnet (chain 1). The last block is the head at read time, timestamp 1798794107 (2027-01-01 09:01:47 UTC). The finalized block at read time was 26756316.
- Contract: Sidenotes `0x6225e2eacdf209fa4c28c14e645135176b805898`. Event: `event Note(bytes32 indexed id, address indexed author, bytes32 indexed targetHash, bytes32 parent, uint8 kind, uint64 prevBlock, uint64 prevAuthorBlock, uint64 prevGlobalBlock, uint256 nonce, string target, string text)`, topic0 `0x94d608d7…0197c`. The ABI came from Sourcify (see `evidence/sidenotes-v11.json`).

## Evidence (all in `evidence/scan-v17.json`, with raw requests and responses)

| Check | Source | Result |
|---|---|---|
| `eth_getLogs` on the whole range, contract address only (all events) | https://ethereum-rpc.publicnode.com | 0 logs |
| `eth_getLogs` on the same range in 4 chunks of up to 2000 blocks | https://rpc.flashbots.net | 0 logs |
| Contract state `lastGlobal()` (selector `0x4313c30f`) at head | publicnode | 26695874 |
| Positive control: `eth_getLogs` at block 26695874 | a mainnet RPC (endpoint omitted) | 1 Note log (logIndex 0x18), so the query method does find this contract's Note events |

- **Fact:** the verified source sets `lastGlobal = height;` right before `emit Note(...)`. `lastGlobal` therefore holds the block of the newest Note ever emitted. At head its value is 26695874, which is before this range starts (26749233).
- **Inference:** two independent log providers and the contract's own state all agree that the range contains **no Note events**. That means no kind 0 notes, no replies and no kind 3 reports.

## New notes read

None. No notes were read, so there was nothing to judge as hide or keep.

## Decisions

- No new entries. The earlier list had 0 entries, and it stays unchanged. Earlier notes were not judged again.
- Only `checked` moves forward, to 26756383.

## Uncertainty and limits

- The positive control failed on both public providers. Publicnode treats that block as an archive request (HTTP 403). Flashbots returned "pruned history unavailable". Both did answer the in-range query without error. The positive control succeeded only on the non-public endpoint. The `lastGlobal` state check does not depend on any log index.
- Blocks 26756317 to 26756383 were not yet finalized at read time. A reorg could in theory add a Note there. The `lastGlobal` check covers only the head that was read.
- The contributor RPC allowed only 10 blocks per `eth_getLogs` and then returned HTTP 429, so it was not used for the range scan.
- Open question: none for this run.

## Machine-readable list

```json
{"hidelists":1,"name":"general","sources":[{"kind":"sidenotes","chain":1,"contract":"0x6225e2eacdf209fa4c28c14e645135176b805898","checked":26756383}],"entries":[]}
```
